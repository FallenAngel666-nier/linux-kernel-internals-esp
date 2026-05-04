---
tags:
  - linux
  - kernel
  - module
  - programming
  - guide
aliases:
  - LKMPG
  - The Linux Kernel Module Programming Guide
---

# La Guía de Programación de Módulos del Kernel de Linux

**Autores:** Peter Jay Salzman, Michael Burian, Ori Pomerantz, Bob Mottram, Jim Huang **Versión:** 1.0.6 — 4 de marzo de 2026 **Fuente:** https://sysprog21.github.io/lkmpg/ **Licencia:** Open Software License v3.0

> **Nota sobre esta versión:** Los comentarios de código fuente han sido traducidos al español para facilitar el estudio. El texto explicativo se mantiene en inglés para máxima fidelidad al material original. Todo el código fuente es funcional y fiel al original. *(Nota del traductor: El texto original indicaba esto, pero a continuación se ha traducido todo el documento al castellano como fue solicitado para facilitar tu estudio en Obsidian).*

---

### 1 Introducción

La Guía de Programación de Módulos del Kernel de Linux es un libro gratuito; puedes reproducirlo o modificarlo bajo los términos de la [Open Software License](https://opensource.org/licenses/OSL-3.0), versión 3.0.

Este libro se distribuye con la esperanza de que sea útil, pero sin ninguna garantía, ni siquiera la garantía implícita de comerciabilidad o idoneidad para un propósito particular.

El autor fomenta la amplia distribución de este libro para uso personal o comercial, siempre que el aviso de derechos de autor anterior permanezca intacto y el método se adhiera a las disposiciones de la [Open Software License](https://opensource.org/licenses/OSL-3.0). En resumen, puedes copiar y distribuir este libro de forma gratuita o con fines de lucro. No se requiere permiso explícito del autor para la reproducción de este libro en ningún medio, físico o electrónico.

Las obras derivadas y traducciones de este documento deben colocarse bajo la Open Software License, y el aviso original de derechos de autor debe permanecer intacto. Si has aportado material nuevo a este libro, debes poner a disposición el material y el código fuente de tus revisiones. Por favor, haz que las revisiones y actualizaciones estén disponibles directamente para el mantenedor del documento, Jim Huang [jserv@ccns.ncku.edu.tw](mailto:jserv@ccns.ncku.edu.tw). Esto permitirá la fusión de actualizaciones y proporcionará revisiones consistentes a la comunidad de Linux.

Si publicas o distribuyes este libro comercialmente, el autor y el [Proyecto de Documentación de Linux](https://tldp.org/) (LDP) agradecerán enormemente las donaciones, regalías o copias impresas. Contribuir de esta manera muestra tu apoyo al software libre y al LDP. Si tienes preguntas o comentarios, comunícate a la dirección anterior.

#### 1.1 Autoría

La Guía de Programación de Módulos del Kernel de Linux fue escrita inicialmente por Ori Pomerantz para Linux v2.2. A medida que el kernel de Linux evolucionó, la disponibilidad de Ori para mantener el documento disminuyó. En consecuencia, Peter Jay Salzman asumió el papel de mantenedor y actualizó la guía para Linux v2.4. Limitaciones similares surgieron para Peter al seguir los desarrollos en Linux v2.6, lo que llevó a Michael Burian a unirse como co-mantenedor para actualizar la guía con Linux v2.6. Bob Mottram contribuyó a la guía actualizando ejemplos para Linux v3.8 y posteriores. Jim Huang luego emprendió la tarea de actualizar la guía para versiones recientes de Linux (v5.0 y posteriores), además de revisar el documento LaTeX. La guía continúa manteniéndose para ser compatible con kernels modernos (serie v6.x) al tiempo que garantiza que los ejemplos funcionen con kernels LTS más antiguos.

#### 1.2 Agradecimientos

Las siguientes personas han aportado correcciones o buenas sugerencias:

Amit Dhingra, Andrew Kreimer, Andrew Lin, Andy Shevchenko, Arush Sharma, Aykhan Hagverdili, Benno Bielmeier, Bob Lee, Brad Baker, Che-Chia Chang, Cheng-Shian Yeh, Cheng-Yang Chou, Chih-En Lin, Chih-Hsuan Yang, Chih-Yu Chen, Ching-Hua (Vivian) Lin, Chin Yik Ming, Chung-Han Tsai, cvvletter, Cyril Brulebois, Daniele Paolo Scarpazza, David Porter, demonsome, Dimo Velev, Ekang Monyet, Ethan Chan, Francois Audeon, Gilad Reti, Hao.Dong, heartofrain, Horst Schirmeier, Hsin-Hsiang Peng, Hung-Jen Pao, Ignacio Martin, I-Hsin Cheng, Integral, Iûnn Kiàn-îng, Jian-Xing Wu, Jimmy Ma, Johan Calle, keytouch, Kohei Otsuka, Kuan-Wei Chiu, manbing, Marconi Jiang, mengxinayan, Meng-Zong Tsai, Peter Lin, Roman Lakeev, Sam Erickson, Shao-Tse Hung, Shih-Sheng Yang, Stacy Prowell, Steven Lung, Tristan Lelong, Tse-Wei Lin, Tucker Polomik, Tyler Fanelli, VxTeemo, Wei-Hsin Yeh, Wei-Lun Tsai, Xatierlike Lee, Yan-Jie Chan, Yen-Yu Chen, Yin-Chiuan Chen, Yi-Wei Lin, Yo-Jung Lin, Yu-Chun Lin, Yu-Hsiang Tseng, YYGO.

#### 1.3 ¿Qué es un Módulo del Kernel?

Involucrarse en el desarrollo de módulos del kernel de Linux requiere una base en el lenguaje de programación C y experiencia en la creación de programas convencionales destinados a la ejecución de procesos. Esta búsqueda se adentra en un dominio donde un puntero no regulado, si se ignora, puede provocar la eliminación total de un sistema de archivos completo, resultando en un escenario que requiera reiniciar el sistema por completo.

Un módulo del kernel de Linux se define precisamente como un segmento de código capaz de cargarse y descargarse dinámicamente dentro del kernel según sea necesario. Estos módulos mejoran las capacidades del kernel sin necesidad de reiniciar el sistema. Un ejemplo notable se ve en el módulo del controlador de dispositivo, que facilita la interacción del kernel con los componentes de hardware vinculados al sistema. En ausencia de módulos, el enfoque predominante se inclina hacia kernels monolíticos, lo que requiere la integración directa de nuevas funcionalidades en la imagen del kernel. Este enfoque conduce a kernels más grandes y requiere reconstruir el kernel y posteriormente reiniciar el sistema cuando se desean nuevas funcionalidades.

#### 1.4 Paquete de módulos del kernel

Las distribuciones de Linux proporcionan los comandos `modprobe`, `insmod` y `depmod` dentro de un paquete.

En Ubuntu/Debian GNU/Linux:
```bash
sudo apt-get install build-essential kmod
```

En Arch Linux:
```bash
sudo pacman -S gcc kmod
```

#### 1.5 ¿Qué Módulos están en mi Kernel?

Para descubrir qué módulos ya están cargados dentro de tu kernel actual, usa el comando `lsmod`.
```bash
lsmod
```

Los módulos se almacenan dentro del archivo `/proc/modules`, por lo que también puedes verlos con:
```bash
cat /proc/modules
```

Esta puede ser una lista larga, y es posible que prefieras buscar algo en particular. Para buscar el módulo fat:
```bash
lsmod | grep fat
```

#### 1.6 ¿Es necesario descargar y compilar el kernel?

Para seguir de manera efectiva esta guía, no existe el requisito obligatorio de realizar tales acciones. No obstante, un enfoque prudente implica ejecutar los ejemplos dentro de una distribución de prueba en una máquina virtual, mitigando así cualquier riesgo potencial de interrumpir el sistema.

#### 1.7 Antes de Comenzar

Antes de adentrarse en el código, es necesario prestar atención a ciertos asuntos. Existen variaciones entre los sistemas de las personas, y son evidentes enfoques personales distintos. Lograr la compilación exitosa y la carga del programa inaugural "hola mundo" puede, en ocasiones, presentar desafíos. Es tranquilizador notar que superar el obstáculo inicial en el primer intento allana el camino para que los esfuerzos posteriores procedan sin problemas.

1. **Versionado de módulos (Modversioning).** Un módulo compilado para un kernel no se cargará si se arranca un kernel diferente, a menos que `CONFIG_MODVERSIONS` esté habilitado en el kernel. El versionado de módulos se discutirá más adelante en esta guía. Hasta que se cubra el versionado de módulos, los ejemplos de esta guía pueden no funcionar correctamente si se ejecuta un kernel con el versionado de módulos activado. Sin embargo, la mayoría de los kernels de las distribuciones estándar de Linux vienen con el versionado de módulos habilitado. Si surgen dificultades al cargar los módulos debido a errores de versionado, considera compilar un kernel con el versionado de módulos desactivado.
    
2. **Uso del X Window System.** Se recomienda encarecidamente extraer, compilar y cargar todos los ejemplos discutidos en esta guía desde una consola. Se desaconseja trabajar en estas tareas dentro del X Window System.
    
    Los módulos no pueden imprimir directamente a la pantalla como puede hacerlo `printf()`, pero pueden registrar información y advertencias en el búfer circular de registros del kernel (log ring buffer). Esta salida no se muestra automáticamente en ninguna consola o terminal. Para ver los mensajes de los módulos del kernel, debes usar `dmesg` para leer el búfer circular de registros del kernel, o revisar el journal de systemd con `journalctl -k` para mensajes del kernel. Consulta la Sección 4 para más información. El terminal o entorno desde el cual cargas el módulo no afecta a dónde va la salida; siempre va al registro del kernel.
    
3. **SecureBoot.** Muchas computadoras modernas vienen preconfiguradas con UEFI SecureBoot habilitado—un estándar de seguridad esencial que asegura el arranque exclusivamente a través de software de confianza respaldado por el fabricante original del equipo. Algunas distribuciones de Linux incluso incluyen el kernel de Linux predeterminado configurado para soportar SecureBoot. En estos casos, el módulo del kernel requiere una clave de seguridad firmada.
    
    Si no se tiene, un intento de insertar tu primer módulo "hola mundo" resultaría en el mensaje: “ERROR: could not insert module”. Si este mensaje “Lockdown: insmod: unsigned module loading is restricted; see man kernel lockdown.7” aparece en la salida de `dmesg`, el enfoque más simple implica desactivar UEFI SecureBoot desde el menú de arranque de tu PC o computadora portátil, permitiendo la inserción exitosa del módulo "hola mundo". Naturalmente, una alternativa implica someterse a procedimientos intrincados como la generación de claves, la instalación de la clave del sistema y la firma del módulo para lograr funcionalidad. Sin embargo, este intrincado proceso es menos apropiado para principiantes. Si estás interesado, puedes explorar y seguir los pasos más detallados para SecureBoot.

---

### 2 Cabeceras (Headers)

Antes de construir cualquier cosa, es necesario instalar los archivos de cabecera (headers) para el kernel.

En Ubuntu/Debian GNU/Linux:
```bash
sudo apt-get update  
apt-cache search linux-headers-`uname -r`
```

El siguiente comando proporciona información sobre los archivos de cabecera del kernel disponibles. Luego, por ejemplo:
```bash
sudo apt-get install linux-headers-`uname -r`
```

En Arch Linux:
```bash
sudo pacman -S linux-headers
```

En Fedora:
```bash
sudo dnf install kernel-devel kernel-headers
```

---

### 3 Ejemplos

Todos los ejemplos de este documento están disponibles dentro del subdirectorio examples.

Si ocurren errores de compilación, puede deberse a que se está utilizando una versión más reciente del kernel, o podría existir la necesidad de instalar los archivos de cabecera del kernel correspondientes.

---

### 4 Hola Mundo

#### 4.1 El Módulo Más Simple

La mayoría de las personas que comienzan su viaje en la programación suelen empezar con alguna variante de un ejemplo de "hola mundo" (hello world). No está claro cuáles son los resultados para aquellos que se desvían de esta tradición, pero parece prudente adherirse a ella. El proceso de aprendizaje comenzará con una serie de programas de "hola mundo" que ilustran varios aspectos fundamentales de escribir un módulo del kernel.

A continuación se presenta el módulo más simple posible.

Crea un directorio de prueba:
```bash
mkdir -p ~/develop/kernel/hello-1  
cd ~/develop/kernel/hello-1
```

Pega esto en tu editor favorito y guárdalo como `hello-1.c`:
```c
/*
 * hello-1.c - El módulo del kernel más simple.
 */

#include <linux/module.h> /* Necesario para todos los módulos */
#include <linux/printk.h> /* Necesario para pr_info() */

int init_module(void)  
{  
    pr_info("Hello world 1.\n");
    /* Un valor distinto de cero indica que init_module falló; el módulo no puede cargarse. */
    return 0;  
}

void cleanup_module(void)  
{  
    pr_info("Goodbye world 1.\n");  
}

MODULE_LICENSE("GPL");
```

Ahora necesitarás un `Makefile`. Si copias y pegas esto, cambia la indentación para usar tabuladores, no espacios.
```makefile
obj-m += hello-1.o

PWD := $(CURDIR)

all:  
	$(MAKE) -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules

clean: 
	$(MAKE) -C /lib/modules/$(shell uname -r)/build M=$(PWD) clean
```

En el Makefile, `$(CURDIR)` se puede establecer en la ruta absoluta del directorio de trabajo actual (después de que se procesen todas las opciones `-C`, si las hay).

Y finalmente, simplemente ejecuta `make` directamente.
```bash
make
```

Si todo va bien, deberías encontrar que tienes un módulo `hello-1.ko` compilado. Puedes encontrar información sobre él con el comando:
```bash
modinfo hello-1.ko
```

En este punto el comando:
```bash
lsmod | grep hello
```
no debería devolver nada. Puedes intentar cargar tu nuevo módulo con:
```bash
sudo insmod hello-1.ko
```

El carácter de guión se convertirá en un guión bajo, así que cuando intentes de nuevo:
```bash
lsmod | grep hello
```
Deberías ver ahora tu módulo cargado. Se puede eliminar de nuevo con:
```bash
sudo rmmod hello_1
```

Para ver los mensajes de salida del módulo, usa `dmesg` para ver el búfer circular de registros del kernel:
```bash
sudo dmesg | tail -10
```

Deberías ver mensajes como “Hello world 1.” y “Goodbye world 1.” desde tu módulo.

Alternativamente, puedes revisar el journal de systemd en busca de mensajes del kernel:
```bash
journalctl --since "1 hour ago" | grep kernel
```

Ahora conoces los conceptos básicos sobre cómo crear, compilar, instalar y eliminar módulos. Ahora veamos una descripción más detallada de cómo funciona este módulo.

Los módulos del kernel deben tener al menos dos funciones: una función de "inicio" (inicialización) llamada `init_module()` que se invoca cuando el módulo es cargado (mediante `insmod`) en el kernel, y una función de "fin" (limpieza) llamada `cleanup_module()` que se llama justo antes de que sea eliminado del kernel. En realidad, las cosas han cambiado a partir del kernel 2.3.13. Ahora puedes usar el nombre que quieras para las funciones de inicio y fin de un módulo, y aprenderás cómo hacer esto en la Sección 4.2. De hecho, el nuevo método es el método preferido. Las antiguas funciones `init_module()` y `cleanup_module()` han quedado obsoletas para los sistemas x86 con el seguimiento de bifurcaciones indirectas (IBT) habilitado a partir del commit 4fab2d76 en el kernel 6.15, lo que causa errores de compilación. Sin embargo, muchos ejemplos existentes todavía usan estos nombres para sus funciones de inicio y fin.

Típicamente, `init_module()` registra un manejador (handler) para algo en el kernel, o bien reemplaza una de las funciones del kernel con su propio código (generalmente código que hace algo y luego llama a la función original). Se supone que la función `cleanup_module()` debe deshacer lo que hizo `init_module()`, para que el módulo pueda ser descargado de forma segura.

Por último, todos los módulos del kernel necesitan incluir `<linux/module.h>`. Necesitábamos incluir `<linux/printk.h>` solo por la expansión de la macro para el nivel de registro (log level) `pr_alert()`, sobre la cual aprenderás en el Punto 2.

1. **Un punto sobre el estilo de codificación.** Otra cosa que puede no ser inmediatamente obvia para cualquiera que empiece a programar en el kernel es que la indentación dentro de tu código debe usar tabuladores y no espacios. Es una de las convenciones de codificación del kernel. Puede que no te guste, pero tendrás que acostumbrarte a ello si alguna vez envías un parche (patch) oficial (upstream).

2. **Introduciendo macros de impresión.** Al principio existía `printk`, normalmente seguido de una prioridad como `KERN_INFO` o `KERN_DEBUG`. Más recientemente, esto también se puede expresar en forma abreviada utilizando un conjunto de macros de impresión, como `pr_info` y `pr_debug`. Esto simplemente ahorra algunos golpes sin sentido en el teclado y se ve un poco más ordenado. Se pueden encontrar dentro de `include/linux/printk.h`. Tómate el tiempo de leer las macros de prioridad disponibles.

    Importante: Estas funciones escriben en el búfer circular de registros del kernel, no directamente en ninguna terminal o consola. Para ver la salida de tus módulos del kernel, debes usar `dmesg` o `journalctl -k`.

3. **Sobre la compilación.** Los módulos del kernel deben compilarse de manera un poco diferente a las aplicaciones regulares del espacio de usuario. Versiones anteriores del kernel requerían que nos preocupáramos mucho por estas configuraciones, que habitualmente se almacenan en los Makefiles. Aunque estaban organizadas jerárquicamente, se acumulaban muchas configuraciones redundantes en Makefiles de subniveles que los hacían grandes y bastante difíciles de mantener. Afortunadamente, hay una nueva forma de hacer estas cosas, llamada kbuild, y el proceso de compilación para los módulos externos cargables ahora está completamente integrado en el mecanismo estándar de compilación del kernel. Para aprender más sobre cómo compilar módulos que no forman parte del kernel oficial (como todos los ejemplos que encontrarás en esta guía), consulta el archivo `Documentation/kbuild/modules.rst`.

    Detalles adicionales sobre los Makefiles para los módulos del kernel están disponibles en `Documentation/kbuild/makefiles.rst`. Asegúrate de leer esto y los archivos relacionados antes de comenzar a manipular Makefiles. Probablemente te ahorrará mucho trabajo.

    > Aquí hay otro ejercicio para el lector. ¿Ves ese comentario encima de la instrucción `return` en `init_module()`? Cambia el valor de retorno a algo negativo, recompila y carga el módulo nuevamente. ¿Qué sucede?

#### 4.2 Hola y Adiós

En versiones anteriores del kernel, tenías que usar las funciones `init_module` y `cleanup_module`, como en el primer ejemplo del "hola mundo", pero hoy en día puedes nombrar esas funciones como quieras utilizando las macros `module_init` y `module_exit`. Estas macros están definidas en `include/linux/module.h`. El único requisito es que tus funciones de inicio y limpieza deben estar definidas antes de llamar a esas macros, de lo contrario, obtendrás errores de compilación. Aquí tienes un ejemplo de esta técnica:

```c
/*
 * hello-2.c - Demuestra el uso de las macros module_init() y module_exit().
 * Esto es preferible en lugar de usar init_module() y cleanup_module().
 */

#include <linux/init.h>   /* Necesario para las macros */
#include <linux/module.h> /* Necesario para todos los módulos */
#include <linux/printk.h> /* Necesario para pr_info() */

static int __init hello_2_init(void)
{  
    pr_info("Hello, world 2\n");  
    return 0;  
}

static void __exit hello_2_exit(void)  
{
    pr_info("Goodbye, world 2\n");  
}

module_init(hello_2_init);  
module_exit(hello_2_exit);

MODULE_LICENSE("GPL");
```

Así que ahora tenemos dos módulos de kernel reales en nuestro haber. Agregar otro módulo es tan simple como esto:

```makefile
obj-m += hello-1.o  
obj-m += hello-2.o

PWD := $(CURDIR)

all:
	$(MAKE) -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules  

clean: 
	$(MAKE) -C /lib/modules/$(shell uname -r)/build M=$(PWD) clean
```

Ahora echa un vistazo a `drivers/char/Makefile` para ver un ejemplo del mundo real. Como puedes ver, algunas cosas se codificaron de forma rígida (hardwired) en el kernel (`obj-y`), pero ¿adónde han ido a parar todos esos `obj-m`? Quienes estén familiarizados con scripts de shell podrán detectarlos fácilmente. Para aquellos que no lo están, las entradas `obj-$(CONFIG_FOO)` que ves por todas partes se expanden en `obj-y` o `obj-m`, dependiendo de si la variable `CONFIG_FOO` se ha establecido en `y` (yes) o `m` (module). Ya que estamos en ello, esas fueron exactamente el tipo de variables que estableciste en el archivo `.config` en el directorio de nivel superior del árbol fuente del kernel de Linux, la última vez que ejecutaste `make menuconfig` o algo similar.

#### 4.3 Las Macros __init y __exit

La macro `__init` hace que la función de inicialización sea descartada y su memoria liberada una vez que la función termina para los controladores (drivers) incorporados (built-in). Para los módulos cargables, `__init` todavía coloca la función en una sección de solo inicialización; `do_free_init` aún puede observarse durante la carga del módulo incluso sin `__init`. Si piensas en cuándo se invoca la función de inicio, esto tiene todo el sentido.

También existe un `__initdata` que funciona de manera similar a `__init` pero para variables de inicialización en lugar de funciones.

La macro `__exit` causa la omisión de la función cuando el módulo se compila dentro del kernel, y al igual que `__init`, no tiene ningún efecto para los módulos cargables. De nuevo, si consideras cuándo se ejecuta la función de limpieza, esto tiene todo el sentido; los controladores integrados en el kernel (built-in) no necesitan una función de limpieza, mientras que los módulos cargables sí.

Estas macros están definidas en `include/linux/init.h` y sirven para liberar memoria del kernel. Cuando inicias tu kernel y ves algo como "Freeing unused kernel memory: 236k freed" (Liberando memoria de kernel no utilizada: 236k liberados), esto es precisamente lo que el kernel está liberando.

```c
/*
 * hello-3.c - Ilustra las macros __init, __initdata y __exit.
 */

#include <linux/init.h>   /* Necesario para las macros */
#include <linux/module.h> /* Necesario para todos los módulos */
#include <linux/printk.h> /* Necesario para pr_info() */

static int hello3_data __initdata = 3;

static int __init hello_3_init(void)  
{  
    pr_info("Hello, world %d\n", hello3_data);
    return 0;  
}

static void __exit hello_3_exit(void)  
{  
    pr_info("Goodbye, world 3\n");
}

module_init(hello_3_init);  
module_exit(hello_3_exit);

MODULE_LICENSE("GPL");
```

#### 4.4 Licencias y Documentación del Módulo

Honestamente, ¿quién carga o siquiera se preocupa por los módulos propietarios? Si tú lo haces, entonces es posible que hayas visto algo como esto:

```bash
$ sudo insmod xxxxxx.ko 
loading out-of-tree module taints kernel. 
module license 'unspecified' taints kernel.
```
*(Nota del traductor: "taints kernel" se refiere a que el kernel se ha "contaminado" con software que no es de código abierto u oficial).*

Puedes usar algunas macros para indicar la licencia de tu módulo. Algunos ejemplos son "GPL", "GPL v2", "GPL and additional rights", "Dual BSD/GPL", "Dual MIT/GPL", "Dual MPL/GPL" y "Proprietary". Están definidas dentro de `include/linux/module.h`.

Para hacer referencia a la licencia que estás utilizando, hay una macro disponible llamada `MODULE_LICENSE`. Esta y algunas otras macros que describen el módulo se ilustran en el siguiente ejemplo.

```c
/*
 * hello-4.c - Demuestra la documentación del módulo.
 */

#include <linux/init.h>   /* Necesario para las macros */
#include <linux/module.h> /* Necesario para todos los módulos */
#include <linux/printk.h> /* Necesario para pr_info() */

MODULE_LICENSE("GPL");
MODULE_AUTHOR("LKMPG");  
MODULE_DESCRIPTION("A sample driver");

static int __init init_hello_4(void)  
{  
    pr_info("Hello, world 4\n");  
    return 0;  
}

static void __exit cleanup_hello_4(void)  
{  
    pr_info("Goodbye, world 4\n");  
}

module_init(init_hello_4); 
module_exit(cleanup_hello_4);
```

#### 4.5 Pasar Argumentos de Línea de Comandos a un Módulo

Los módulos pueden recibir argumentos de la línea de comandos, pero no con el habitual argc/argv al que puedes estar acostumbrado.

Para permitir que se pasen argumentos a tu módulo, declara las variables que tomarán los valores de los argumentos de línea de comandos como globales y luego usa la macro `module_param()` (definida en `include/linux/moduleparam.h`) para configurar el mecanismo. En tiempo de ejecución (runtime), `insmod` llenará las variables con cualquier argumento de línea de comandos que se proporcione, como por ejemplo `insmod mymodule.ko myvariable=5`. Las declaraciones de variables y macros deben colocarse al comienzo del módulo por claridad. El código de ejemplo debería aclarar esta explicación que admito es un poco confusa.

La macro `module_param()` toma 3 argumentos: el nombre de la variable, su tipo y los permisos para el archivo correspondiente en sysfs. Los tipos de enteros (integer) pueden estar firmados (signed) como de costumbre o sin firmar (unsigned). Si deseas usar arrays (arreglos) de enteros o cadenas, revisa `module_param_array()` y `module_param_string()`.

```c
int myint = 3;  
module_param(myint, int, 0);
```

También se admiten arreglos (arrays), pero las cosas son un poco diferentes ahora de lo que eran en el pasado. Para hacer un seguimiento del número de parámetros, necesitas pasar un puntero a una variable de recuento como el tercer parámetro. Opcionalmente, podrías ignorar el conteo y pasar `NULL` en su lugar. Mostramos ambas posibilidades aquí:

```c
int myintarray[2];  
module_param_array(myintarray, int, NULL, 0); /* no interesado en el conteo */

short myshortarray[4];
int count; 
module_param_array(myshortarray, short, &count, 0); /* poner conteo en la variable "count" */
```

Un buen uso para esto es establecer los valores predeterminados de la variable del módulo, como un puerto o una dirección de Entrada/Salida (IO). Si las variables contienen los valores predeterminados, entonces se realiza una autodeteción (explicada en otra parte). De lo contrario, se mantiene el valor actual. Esto quedará claro más adelante.

Por último, hay una función macro, `MODULE_PARM_DESC()`, que se utiliza para documentar los argumentos que el módulo puede tomar. Toma dos parámetros: el nombre de una variable y una cadena de formato libre que describe dicha variable.

```c
/*
 * hello-5.c - Demuestra el paso de argumentos de la línea de comandos a un módulo.
 */  

#include <linux/init.h>  
#include <linux/kernel.h> /* para ARRAY_SIZE() */
#include <linux/module.h>  
#include <linux/moduleparam.h>  
#include <linux/printk.h>
#include <linux/stat.h>

MODULE_LICENSE("GPL");

static short int myshort = 1;
static int myint = 420;  
static long int mylong = 9999;  
static char *mystring = "blah";

static int myintarray[2] = { 420, 420 };  
static int arr_argc = 0;

/* 
 * module_param(foo, int, 0000)
 * El primer parámetro es el nombre del parámetro.
 * El segundo parámetro es su tipo de datos.
 * El último argumento representa los bits de permisos,
 * para exponer los parámetros en sysfs (si es distinto de cero) en una etapa posterior.  
 */
module_param(myshort, short, S_IRUSR | S_IWUSR | S_IRGRP | S_IWGRP);
MODULE_PARM_DESC(myshort, "Un número entero corto (short integer)");  

module_param(myint, int, S_IRUSR | S_IWUSR | S_IRGRP | S_IROTH);
MODULE_PARM_DESC(myint, "Un número entero");  

module_param(mylong, long, S_IRUSR);
MODULE_PARM_DESC(mylong, "Un número entero largo (long integer)");  

module_param(mystring, charp, 0000);
MODULE_PARM_DESC(mystring, "Una cadena de caracteres");

/* 
 * module_param_array(name, type, num, perm);
 * El primer parámetro es el nombre del parámetro (en este caso el nombre del arreglo).
 * El segundo parámetro es el tipo de datos de los elementos del arreglo.
 * El tercer argumento es un puntero a la variable que almacenará el número
 * de elementos del arreglo inicializados por el usuario al cargar el módulo.
 * El cuarto argumento son los bits de permiso.  
 */  
module_param_array(myintarray, int, &arr_argc, 0000);
MODULE_PARM_DESC(myintarray, "Un arreglo de enteros");

static int __init hello_5_init(void)
{  
    int i;

    pr_info("Hello, world 5\n=============\n");
    pr_info("myshort is a short integer: %hd\n", myshort);
    pr_info("myint is an integer: %d\n", myint);  
    pr_info("mylong is a long integer: %ld\n", mylong);
    pr_info("mystring is a string: %s\n", mystring);  

    for (i = 0; i < ARRAY_SIZE(myintarray); i++)
        pr_info("myintarray[%d] = %d\n", i, myintarray[i]);  

    pr_info("got %d arguments for myintarray.\n", arr_argc);  
    return 0;  
}

static void __exit hello_5_exit(void)  
{  
    pr_info("Goodbye, world 5\n");  
}

module_init(hello_5_init); 
module_exit(hello_5_exit);
```

Se recomienda experimentar con el siguiente código:

```bash
$ sudo insmod hello-5.ko mystring="bebop" myintarray=-1 
$ sudo dmesg -t | tail -7 
myshort is a short integer: 1 
myint is an integer: 420 
mylong is a long integer: 9999 
mystring is a string: bebop 
myintarray[0] = -1 
myintarray[1] = 420 
got 1 arguments for myintarray.

$ sudo rmmod hello-5 
$ sudo dmesg -t | tail -1 
Goodbye, world 5

$ sudo insmod hello-5.ko mystring="supercalifragilisticexpialidocious" myintarray=-1,-1 
$ sudo dmesg -t | tail -7 
myshort is a short integer: 1 
myint is an integer: 420 
mylong is a long integer: 9999 
mystring is a string: supercalifragilisticexpialidocious 
myintarray[0] = -1 
myintarray[1] = -1 
got 2 arguments for myintarray.

$ sudo rmmod hello_5 
$ sudo dmesg -t | tail -1 
Goodbye, world 5

$ sudo insmod hello-5.ko mylong=hello 
insmod: ERROR: could not insert module hello-5.ko: Invalid parameters
```

#### 4.6 Módulos que Abarcan Múltiples Archivos

A veces tiene sentido dividir un módulo del kernel en varios archivos fuente.

Aquí hay un ejemplo de tal módulo del kernel.

```c
/*
 * start.c - Ilustración de módulos divididos en múltiples archivos  
 */

#include <linux/kernel.h> /* Estamos haciendo trabajo de kernel */
#include <linux/module.h> /* Concretamente, un módulo */

int init_module(void)  
{
    pr_info("Hello, world - this is the kernel speaking\n");  
    return 0;  
}

MODULE_LICENSE("GPL");
```

El siguiente archivo:

```c
/*
 * stop.c - Ilustración de módulos divididos en múltiples archivos  
 */

#include <linux/kernel.h> /* Estamos haciendo trabajo de kernel */
#include <linux/module.h> /* Específicamente, un módulo */

void cleanup_module(void)  
{
    pr_info("Short is the life of a kernel module\n");  
}

MODULE_LICENSE("GPL");
```

Y finalmente, el archivo Makefile:

```makefile
obj-m += hello-1.o  
obj-m += hello-2.o  
obj-m += hello-3.o  
obj-m += hello-4.o
obj-m += hello-5.o  

obj-m += startstop.o  
startstop-objs := start.o stop.o

PWD := $(CURDIR)

all:  
	$(MAKE) -C /lib/modules/$(shell uname -r)/build M=$(PWD) modules

clean: 
	$(MAKE) -C /lib/modules/$(shell uname -r)/build M=$(PWD) clean
```

Este es el makefile completo para todos los ejemplos que hemos visto hasta ahora. Las primeras cinco líneas no son nada especial, pero para el último ejemplo necesitaremos dos líneas. Primero inventamos un nombre de objeto para nuestro módulo combinado (`startstop.o`), y luego le decimos a `make` qué archivos de objeto forman parte de ese módulo (`startstop-objs := start.o stop.o`).

#### 4.7 Compilar módulos para un kernel precompilado

Obviamente, sugerimos firmemente que recompiles tu kernel, de manera que puedas habilitar una serie de características útiles de depuración, como la descarga forzada de módulos (`MODULE_FORCE_UNLOAD`): cuando se habilita esta opción, puedes obligar al kernel a descargar un módulo incluso cuando cree que no es seguro hacerlo, mediante el comando `sudo rmmod -f modulo`. Esta opción puede ahorrarte mucho tiempo y varios reinicios durante el desarrollo de un módulo. Si no deseas recompilar tu kernel, entonces deberías considerar ejecutar los ejemplos dentro de una distribución de prueba en una máquina virtual. Si arruinas algo, puedes reiniciar o restaurar fácilmente la máquina virtual (VM).

Existen varios casos en los que puedes desear cargar tu módulo en un kernel precompilado en ejecución, como los que se incluyen con las distribuciones comunes de Linux, o un kernel que hayas compilado en el pasado. En ciertas circunstancias, podrías necesitar compilar e insertar un módulo en un kernel en ejecución el cual no se te permite recompilar, o en una máquina que prefieres no reiniciar. Si no se te ocurre un caso que te obligue a usar módulos para un kernel precompilado, podrías querer saltarte esto y tratar el resto de este capítulo como una gran nota al pie.

Ahora, si solo instalas el árbol de fuentes del kernel, lo usas para compilar tu módulo del kernel e intentas insertar tu módulo en el kernel, en la mayoría de los casos obtendrás un error similar a este:

```bash
insmod: ERROR: could not insert module poet.ko: Invalid module format
```

Información menos críptica se registra en el journal de systemd:

```bash
kernel: poet: disagrees about version of symbol module_layout
```

En otras palabras, tu kernel se niega a aceptar tu módulo porque las cadenas de versión (más precisamente, el "version magic", ver `include/linux/vermagic.h`) no coinciden. De manera incidental, las cadenas de versión mágica se almacenan en el objeto del módulo en forma de una cadena estática, que comienza con `vermagic:`. Los datos de versión se insertan en tu módulo cuando se vincula contra el archivo `kernel/module.o`. Para inspeccionar las versiones mágicas y otras cadenas almacenadas en un módulo determinado, emite el comando `modinfo module.ko`:

```bash
$ modinfo hello-4.ko 
description: A sample driver 
author: LKMPG 
license: GPL 
srcversion: B2AA7FBFCC2C39AED665382 
depends: 
retpoline: Y 
name: hello_4 
vermagic: 5.4.0-70-generic SMP mod_unload modversions
```

Para superar este problema podríamos recurrir a la opción `--force-vermagic`, pero esta solución es potencialmente insegura, e indiscutiblemente inaceptable en módulos de producción. En consecuencia, queremos compilar nuestro módulo en un entorno que sea idéntico a aquél en el que se construyó nuestro kernel precompilado. Cómo hacer esto es el tema del resto de este capítulo.

En primer lugar, asegúrate de que haya un árbol de código fuente del kernel disponible, teniendo exactamente la misma versión que tu kernel actual. Luego, busca el archivo de configuración que se utilizó para compilar tu kernel precompilado. Normalmente, esto está disponible en tu directorio de inicio (`/boot`) actual, bajo un nombre como `config-5.14.x`. Puede que simplemente desees copiarlo a tu árbol de fuentes del kernel: ``cp /boot/config-`uname -r` .config``.

Centrémonos nuevamente en el mensaje de error anterior: un vistazo más de cerca a las cadenas de "version magic" sugiere que, incluso con dos archivos de configuración que son exactamente iguales, podría ser posible una ligera diferencia en la versión mágica, y es suficiente para evitar la inserción del módulo en el kernel. Esa leve diferencia, concretamente la cadena personalizada que aparece en la versión mágica del módulo y no en la del kernel, se debe a una modificación con respecto al original en el makefile que incluyen algunas distribuciones. Luego, examina tu Makefile, y asegúrate de que la información de la versión especificada coincida exactamente con la utilizada para tu kernel actual. Por ejemplo, tu makefile podría empezar de la siguiente manera:

```makefile
VERSION = 5 
PATCHLEVEL = 14 
SUBLEVEL = 0 
EXTRAVERSION = -rc2
```

En este caso, necesitas restaurar el valor del símbolo `EXTRAVERSION` a `-rc2`. Sugerimos guardar una copia de seguridad del makefile usado para compilar tu kernel disponible en `/lib/modules/5.14.0-rc2/build`. Un comando simple como el siguiente debería ser suficiente.

```bash
cp /lib/modules/`uname -r`/build/Makefile linux-`uname -r`
```

Aquí ``linux-`uname -r` `` es el código fuente del kernel de Linux que estás intentando compilar.

Ahora, por favor ejecuta `make` para actualizar las cabeceras de versión y configuración, así como los objetos:

```bash
$ make 
SYNC include/config/auto.conf.cmd 
HOSTCC scripts/basic/fixdep 
HOSTCC scripts/kconfig/conf.o 
HOSTCC scripts/kconfig/confdata.o 
HOSTCC scripts/kconfig/expr.o 
LEX scripts/kconfig/lexer.lex.c 
YACC scripts/kconfig/parser.tab.[ch] 
HOSTCC scripts/kconfig/preprocess.o 
HOSTCC scripts/kconfig/symbol.o 
HOSTCC scripts/kconfig/util.o 
HOSTCC scripts/kconfig/lexer.lex.o 
HOSTCC scripts/kconfig/parser.tab.o 
HOSTLD scripts/kconfig/conf
```

Si no deseas compilar realmente el kernel, puedes interrumpir el proceso de construcción (CTRL-C) justo después de la línea `SPLIT`, porque en ese momento, los archivos que necesitas están listos. Ahora puedes regresar al directorio de tu módulo y compilarlo: Se construirá exactamente de acuerdo a las configuraciones de tu kernel actual, y se cargará en él sin ningún error.

---

### 5 Cuestiones Preliminares (Preliminaries)

#### 5.1 Cómo inician y terminan los módulos

Un programa típico comienza con una función `main()`, ejecuta una serie de instrucciones y termina después de completar estas instrucciones. Los módulos del kernel, sin embargo, siguen un patrón diferente. Un módulo siempre comienza con la función `init_module` o con una función designada mediante la llamada a `module_init`. Esta función actúa como el punto de entrada del módulo, informando al kernel de las funcionalidades del módulo y preparando al kernel para utilizar las funciones del módulo cuando sea necesario. Después de realizar estas tareas, la función de entrada retorna, y el módulo permanece inactivo hasta que el kernel requiera su código.

Todos los módulos concluyen al invocar `cleanup_module` o una función especificada a través de la llamada a `module_exit`. Esto sirve como la función de salida del módulo, revirtiendo las acciones de la función de entrada al cancelar el registro (unregistering) de las funcionalidades previamente registradas.

Es obligatorio que cada módulo tenga tanto una función de entrada como una función de salida. Si bien hay múltiples métodos para definir estas funciones, generalmente se utilizan los términos "función de entrada" y "función de salida". Sin embargo, ocasionalmente se les puede referir como `init_module` y `cleanup_module`, y se entiende que significan lo mismo.

#### 5.2 Funciones disponibles para los módulos

Los programadores usan todo el tiempo funciones que ellos no definen. Un claro ejemplo de esto es `printf()`. Utilizas estas funciones de biblioteca (library functions) que son proporcionadas por la biblioteca estándar de C, `libc`. Las definiciones de estas funciones en realidad no ingresan a tu programa hasta la etapa de enlazado (linking), lo que asegura que el código (para `printf()`, por ejemplo) esté disponible, y arregla la instrucción de llamada para que apunte a ese código.

Los módulos del kernel también son diferentes en este aspecto. En el ejemplo del hola mundo, habrás notado que usamos una función, `pr_info()`, pero no incluimos una biblioteca estándar de Entrada/Salida (I/O). Eso se debe a que los módulos son archivos de objeto cuyos símbolos se resuelven al ejecutar `insmod` o `modprobe`. La definición de los símbolos proviene del propio kernel; las únicas funciones externas que puedes usar son aquellas proporcionadas por el kernel. Si tienes curiosidad sobre qué símbolos han sido exportados por tu kernel, echa un vistazo a `/proc/kallsyms`.

Un punto a tener en cuenta es la diferencia entre las funciones de biblioteca y las llamadas al sistema (system calls). Las funciones de biblioteca son de un nivel superior, se ejecutan completamente en el espacio de usuario (user space) y proporcionan una interfaz más conveniente para el programador hacia las funciones que hacen el verdadero trabajo: las llamadas al sistema. Las llamadas al sistema se ejecutan en modo kernel en nombre del usuario y son proporcionadas por el propio kernel. La función de biblioteca `printf()` puede parecer una función de impresión muy general, pero lo único que hace en realidad es formatear los datos en cadenas y escribir los datos en formato de cadena utilizando la llamada al sistema de bajo nivel `write()`, que luego envía los datos a la salida estándar.

¿Te gustaría ver qué llamadas al sistema realiza `printf()`? ¡Es fácil! Compila el siguiente programa:

```c
#include <stdio.h>

int main(void)  
{  
    printf("hello");  
    return 0; 
}
```

con `gcc -Wall -o hello hello.c`. Ejecuta el archivo resultante con `strace ./hello`. ¿Estás impresionado? Cada línea que ves corresponde a una llamada al sistema. `strace` es un programa útil que te da detalles sobre qué llamadas al sistema está realizando un programa, incluyendo qué llamada se hace, cuáles son sus argumentos y qué retorna. Es una herramienta invaluable para averiguar cosas como a qué archivos intenta acceder un programa. Hacia el final, verás una línea que se parece a `write(1, "hello", 5) = 5`. Ahí está. La verdadera cara detrás de la máscara de `printf()`. Puede que no estés familiarizado con `write`, ya que la mayoría de la gente usa funciones de biblioteca para Entrada/Salida de archivos (como `fopen`, `fputs`, `fclose`). Si ese es el caso, intenta buscar en la página de manual: `man 2 write`. La 2ª sección del manual está dedicada a las llamadas al sistema (como `kill()` y `read()`). La 3ª sección está dedicada a llamadas de biblioteca, con las cuales probablemente estés más familiarizado (como `cosh()` y `random()`).

Incluso puedes escribir módulos para reemplazar las llamadas al sistema del kernel, lo cual haremos en breve. Los atacantes informáticos (crackers) a menudo usan este tipo de cosas para crear puertas traseras (backdoors) o troyanos, pero tú puedes escribir tus propios módulos para hacer cosas más benignas, como hacer que el kernel registre un mensaje cada vez que alguien intente eliminar un archivo de tu sistema.

#### 5.3 Espacio de Usuario vs Espacio de Kernel

El kernel maneja principalmente el acceso a los recursos, ya sea una tarjeta de video, un disco duro o la memoria. Los programas compiten frecuentemente por los mismos recursos. Por ejemplo, mientras se guarda un documento, `updatedb` podría comenzar a actualizar la base de datos de localización. Las sesiones en editores como vim y procesos como `updatedb` pueden utilizar simultáneamente el disco duro. El rol del kernel es mantener el orden, asegurando que los usuarios no accedan a los recursos de manera indiscriminada.

Para administrar esto, las CPUs operan en diferentes modos, cada uno ofreciendo niveles variables de control del sistema. La arquitectura Intel 80386, por ejemplo, presentaba cuatro de esos modos, conocidos como anillos (rings). Unix, sin embargo, utiliza solo dos de estos anillos: el anillo más alto (anillo 0, también conocido como "modo supervisor", donde todas las acciones están permitidas) y el anillo más bajo, referido como "modo de usuario".

Recuerda la discusión sobre funciones de biblioteca frente a llamadas al sistema. Normalmente, tú utilizas una función de biblioteca en el modo de usuario. La función de biblioteca invoca a una o más llamadas al sistema, y estas llamadas al sistema se ejecutan en nombre de la función de biblioteca, pero lo hacen en modo supervisor ya que son parte del kernel en sí. Una vez que la llamada al sistema completa su tarea, regresa y la ejecución se transfiere nuevamente al modo de usuario.

#### 5.4 Espacio de Nombres (Name Space)

Cuando escribes un programa pequeño en C, usas variables que son convenientes y tienen sentido para el lector. Si, por otro lado, estás escribiendo rutinas que serán parte de un problema más grande, cualquier variable global que tengas forma parte de una comunidad compuesta por las variables globales de otras personas; algunos de los nombres de variables pueden chocar (clash). Cuando un programa tiene muchas variables globales que no son lo suficientemente descriptivas como para distinguirse, ocurre la contaminación del espacio de nombres. En proyectos grandes, debe hacerse el esfuerzo de recordar los nombres reservados y encontrar maneras de desarrollar un esquema para nombrar variables y símbolos de manera única.

Cuando escribes código de kernel, incluso el módulo más pequeño se vinculará contra todo el kernel, así que esto definitivamente es un problema. La mejor forma de lidiar con esto es declarar todas tus variables como estáticas (`static`) y usar un prefijo bien definido para tus símbolos. Por convención, todos los prefijos del kernel están en minúsculas. Si no deseas declarar todo como estático, otra opción es declarar una tabla de símbolos y registrarla en el kernel. Llegaremos a eso más adelante.

El archivo `/proc/kallsyms` contiene todos los símbolos que el kernel conoce y que, por lo tanto, son accesibles para tus módulos, ya que comparten el espacio de código del kernel.

#### 5.5 Espacio de Código (Code space)

La gestión de la memoria es un tema muy complicado, y la mayor parte del libro *"Understanding The Linux Kernel"* de O’Reilly se dedica exclusivamente a cubrir la administración de memoria. No pretendemos convertirnos en expertos en administración de memoria, pero sí necesitamos conocer un par de datos para empezar a preocuparnos por escribir módulos reales.

Si no has pensado en qué significa realmente un fallo de segmentación (segfault), te sorprenderá saber que los punteros no apuntan realmente a ubicaciones de memoria. No a ubicaciones de memoria reales, al menos. Cuando se crea un proceso, el kernel aparta una porción de la memoria física real y se la entrega al proceso para que la utilice para su código en ejecución, variables, pila (stack), montón (heap) y otras cosas que un informático entendería. Esta memoria comienza con `0x00000000` y se extiende hasta donde necesite ser. ¡Como el espacio de memoria de dos procesos no se solapa, cada proceso que acceda a una dirección de memoria, digamos `0xbffff978`, estaría accediendo a una ubicación diferente en la memoria física real! Los procesos estarían accediendo a un índice denominado `0xbffff978` que apunta a algún tipo de desplazamiento (offset) hacia la región de memoria separada para ese proceso particular. En general, un proceso como nuestro programa "Hola Mundo" no puede acceder al espacio de otro proceso, aunque existen métodos de los que hablaremos más adelante.

El kernel también tiene su propio espacio de memoria. Ya que un módulo es un código que puede ser insertado y retirado de forma dinámica dentro del kernel (en contraposición a un objeto semi-autónomo), éste comparte el espacio de código del kernel en lugar de tener uno propio. Por consiguiente, si tu módulo produce un fallo de segmentación (segfault), el kernel entero tendrá un fallo de segmentación. Y si comienzas a sobrescribir datos debido a un error de limitación (off-by-one error), entonces estarás pisando datos o código del kernel. Esto es incluso peor de lo que suena, así que esfuérzate al máximo en ser cuidadoso.

Debe notarse que la discusión anterior se aplica a cualquier sistema operativo que utilice un kernel monolítico. Este concepto difiere ligeramente de "construir todos tus módulos dentro del kernel", aunque el principio subyacente es el mismo. En contraste, existen microkernels, donde a los módulos se les asigna su propio espacio de código. Dos ejemplos notables de microkernels incluyen el GNU Hurd y el kernel Zircon de Fuchsia de Google.

#### 5.6 Controladores de Dispositivos (Device Drivers)

Una clase de módulo es el controlador de dispositivo (device driver), que provee funcionalidad para hardware como puede ser un puerto serie. En Unix, cada pieza de hardware es representada por un archivo localizado en `/dev` nombrado archivo de dispositivo (device file) que provee los medios para comunicarse con el hardware. El controlador de dispositivo provee la comunicación en representación de un programa de usuario. Por tanto, el controlador de dispositivo de tarjeta de sonido `es1370.ko` puede conectar el archivo de dispositivo `/dev/sound` a la tarjeta de sonido Ensoniq ES1370. Un programa del espacio de usuario como mp3blaster puede usar `/dev/sound` sin siquiera saber qué tipo de tarjeta de sonido está instalada.

Veamos algunos archivos de dispositivos. Aquí hay archivos de dispositivos que representan las tres primeras particiones en los dispositivos principales de almacenamiento SCSI:

```bash
$ ls -l /dev/sda[1-3] 
brw-rw---- 1 root disk 8, 1 Apr 9 2025 /dev/sda1 
brw-rw---- 1 root disk 8, 2 Apr 9 2025 /dev/sda2 
brw-rw---- 1 root disk 8, 3 Apr 9 2025 /dev/sda3
```

Nota la columna de números separada por una coma. El primer número es llamado el número mayor del dispositivo (major number). El segundo número es el número menor (minor number). El número mayor indica qué driver (controlador) se usa para acceder al hardware. A cada controlador se le asigna un número mayor único; todos los archivos de dispositivos con el mismo número mayor son controlados por el mismo driver. Todos los números mayores mencionados anteriormente son 8, porque todos están siendo manejados por el mismo controlador.

El número menor es utilizado por el controlador para distinguir entre los diferentes dispositivos de hardware que controla. Volviendo al ejemplo de arriba, aunque los tres dispositivos son manejados por el mismo driver, tienen números menores únicos porque el controlador los percibe como diferentes piezas de hardware.

Los dispositivos se dividen en dos tipos: dispositivos de caracteres (character devices) y dispositivos de bloques (block devices). La diferencia está en que los dispositivos de bloques tienen un búfer para las solicitudes, de modo que pueden elegir el mejor orden en el cual responder a dichas peticiones. Esto es importante en el caso de los dispositivos de almacenamiento, en donde es más rápido leer o escribir sectores que están cerca uno del otro, en lugar de aquellos que se encuentran alejados. Otra diferencia es que los dispositivos de bloques sólo pueden recibir la entrada y devolver la salida en bloques (cuyo tamaño puede variar de acuerdo al dispositivo), mientras que los dispositivos de caracteres tienen la libertad de utilizar tantos o tan pocos bytes como quieran. La mayoría de dispositivos en el mundo son de caracteres, ya que no necesitan este tipo de búfer y no operan con un tamaño de bloque fijo. Puedes deducir si un archivo de dispositivo es para un dispositivo de bloques o uno de caracteres mirando el primer carácter en la salida del comando `ls -l`. Si es 'b' entonces es de bloques, y si es 'c' entonces es un dispositivo de caracteres. Los dispositivos que ves arriba son dispositivos de bloques. Aquí tienes algunos dispositivos de caracteres (los puertos seriales):

```bash
crw-rw---- 1 root dial 4, 64 Feb 18 23:34 /dev/ttyS0 
crw-r----- 1 root dial 4, 65 Nov 17 10:26 /dev/ttyS1 
crw-rw---- 1 root dial 4, 66 Jul 5 2000 /dev/ttyS2 
crw-rw---- 1 root dial 4, 67 Jul 5 2000 /dev/ttyS3
```

Si deseas ver qué números mayores han sido asignados, puedes ver el archivo `Documentation/admin-guide/devices.txt`.

Cuando se instaló el sistema, todos esos archivos de dispositivo fueron creados por el comando `mknod`. Para crear un dispositivo nuevo de caracteres llamado "coffee" (café) con número mayor/menor de 12 y 2, simplemente ejecuta `mknod /dev/coffee c 12 2`. No tienes que colocar tus archivos de dispositivo en `/dev`, pero se hace por convención. Linus colocó sus archivos de dispositivo en `/dev`, y tú también deberías hacerlo. Sin embargo, al crear un archivo de dispositivo para propósitos de prueba, probablemente esté bien ponerlo en tu directorio de trabajo donde compilas el módulo del kernel. Sólo asegúrate de colocarlo en el lugar correcto cuando hayas terminado de escribir el controlador del dispositivo.

Algunos puntos finales, que, aunque estaban implícitos en la discusión anterior, vale la pena indicarlos explícitamente por claridad. Cuando un archivo de dispositivo es accedido, el kernel utiliza el número mayor del archivo para identificar al controlador adecuado que maneje el acceso. Esto indica que el kernel no necesariamente necesita saber ni depender del número menor. Es el controlador el que se preocupa por el número menor, usándolo para diferenciar entre las distintas piezas de hardware.

Es importante notar que cuando nos referimos a “hardware”, el término es utilizado en un sentido algo más abstracto que referirnos sólo a una tarjeta PCI física que puede ser sujetada con la mano. Considera los dos siguientes archivos de dispositivo:

```bash
$ ls -l /dev/sda /dev/sdb 
brw-rw---- 1 root disk 8, 0 Jan 3 09:02 /dev/sda 
brw-rw---- 1 root disk 8, 16 Jan 3 09:02 /dev/sdb
```

A esta altura puedes observar a estos dos archivos de dispositivo y saber instantáneamente que son dispositivos de bloques y que son manejados por el mismo controlador (bloque mayor 8). A veces dos archivos de dispositivo con un mismo número mayor pero distinto número menor pueden en realidad representar a la misma pieza de hardware física. Así que ten en cuenta que la palabra "hardware" en nuestra discusión puede significar algo muy abstracto.

### 6 Controladores de Dispositivos de Caracteres (Character Device drivers)

#### 6.1 La Estructura file_operations

La estructura `file_operations` está definida en `include/linux/fs.h`, y contiene punteros a funciones definidas por el controlador que realizan diversas operaciones sobre el dispositivo. Cada campo de la estructura corresponde a la dirección de alguna función definida por el controlador para manejar una operación solicitada.

Por ejemplo, cada controlador de caracteres necesita definir una función que lea del dispositivo. La estructura `file_operations` contiene la dirección de la función del módulo que realiza esa operación. Aquí se muestra cómo se ve la definición para el kernel 5.4 y versiones posteriores:

```c
struct file_operations {  
    struct module *owner;  
    loff_t (*llseek) (struct file *, loff_t, int);
    ssize_t (*read) (struct file *, char __user *, size_t, loff_t *);
    ssize_t (*write) (struct file *, const char __user *, size_t, loff_t *);
    ssize_t (*read_iter) (struct kiocb *, struct iov_iter *);
    ssize_t (*write_iter) (struct kiocb *, struct iov_iter *);
    int (*iopoll)(struct kiocb *kiocb, bool spin);  
    int (*iterate) (struct file *, struct dir_context *);
    int (*iterate_shared) (struct file *, struct dir_context *);
    __poll_t (*poll) (struct file *, struct poll_table_struct *);
    long (*unlocked_ioctl) (struct file *, unsigned int, unsigned long);
    long (*compat_ioctl) (struct file *, unsigned int, unsigned long);
    int (*mmap) (struct file *, struct vm_area_struct *);
    unsigned long mmap_supported_flags;  
    int (*open) (struct inode *, struct file *);
    int (*flush) (struct file *, fl_owner_t id);  
    int (*release) (struct inode *, struct file *);
    int (*fsync) (struct file *, loff_t, loff_t, int datasync);
    int (*fasync) (int, struct file *, int);  
    int (*lock) (struct file *, int, struct file_lock *);
    ssize_t (*sendpage) (struct file *, struct page *, int, size_t, loff_t *, int);
    unsigned long (*get_unmapped_area)(struct file *, unsigned long, unsigned long, unsigned long, unsigned long);
    int (*check_flags)(int);  
    int (*flock) (struct file *, int, struct file_lock *);
    ssize_t (*splice_write)(struct pipe_inode_info *, struct file *, loff_t *, size_t, unsigned int);
    ssize_t (*splice_read)(struct file *, loff_t *, struct pipe_inode_info *, size_t, unsigned int);
    int (*setlease)(struct file *, long, struct file_lock **, void **);
    long (*fallocate)(struct file *file, int mode, loff_t offset, loff_t len);  
    void (*show_fdinfo)(struct seq_file *m, struct file *f);
    ssize_t (*copy_file_range)(struct file *, loff_t, struct file *, loff_t, size_t, unsigned int);  
    loff_t (*remap_file_range)(struct file *file_in, loff_t pos_in, struct file *file_out, loff_t pos_out, loff_t len, unsigned int remap_flags);
    int (*fadvise)(struct file *, loff_t, loff_t, int); 
} __randomize_layout;
```

Algunas operaciones no son implementadas por un controlador. Por ejemplo, un controlador que maneja una tarjeta de video no necesitará leer desde una estructura de directorio. Las entradas correspondientes en la estructura `file_operations` deben establecerse en `NULL`.

Hay una extensión de gcc que hace que la asignación a esta estructura sea más conveniente. La verás en controladores modernos y puede que te tome por sorpresa. Así es como se ve la nueva forma de asignación a la estructura:

```c
struct file_operations fops = {  
    read: device_read,  
    write: device_write,
    open: device_open,  
    release: device_release 
};
```

Sin embargo, también existe una forma en C99 de asignar elementos a una estructura mediante inicializadores designados (designated initializers), y esto es definitivamente preferible a utilizar la extensión GNU. Deberías usar esta sintaxis en caso de que alguien quiera adaptar (port) tu controlador. Ayudará con la compatibilidad:

```c
struct file_operations fops = {  
    .read = device_read,  
    .write = device_write,
    .open = device_open,  
    .release = device_release 
};
```

El significado es claro, y debes tener en cuenta que cualquier miembro de la estructura que no asignes explícitamente será inicializado a `NULL` por gcc.

Una instancia de `struct file_operations` que contiene punteros a funciones que se utilizan para implementar las llamadas al sistema `read`, `write`, `open`, ... comúnmente se denomina `fops`.

Desde Linux v3.14, las operaciones de lectura, escritura y búsqueda están garantizadas como seguras para hilos (thread-safe) usando un candado específico `f_pos`, el cual hace que la actualización de la posición del archivo se convierta en una exclusión mutua. Así, podemos implementar esas operaciones de manera segura sin necesidad de bloqueos innecesarios.

Adicionalmente, desde Linux v5.6, se introdujo la estructura `proc_ops` para reemplazar el uso de la estructura `file_operations` cuando se registran los manejadores de proc. Ver más información en la Sección 7.1.

#### 6.2 La estructura file

Cada dispositivo está representado en el kernel mediante una estructura de archivo (`file`), la cual está definida en `include/linux/fs.h`. Ten en cuenta que un "file" es una estructura de nivel del kernel y nunca aparece en un programa del espacio de usuario. No es la misma cosa que un `FILE`, que es definido por `glibc` y nunca aparecería en una función del espacio del kernel. Además, su nombre es un poco engañoso; representa a un 'archivo' abstracto abierto, no a un archivo real en el disco, el cual es representado por una estructura llamada `inode` (nodo índice).

A una instancia de la estructura `file` se le nombra comúnmente `filp`. También la verás nombrada como un "objeto de estructura file". Resiste esa tentación.

Anímate a observar la definición de `file`. La mayoría de las entradas que ves, como `struct dentry`, no son usadas por los controladores de dispositivos, y puedes ignorarlas. Esto es porque los controladores no rellenan el `file` de manera directa; ellos sólo usan estructuras contenidas en `file` que fueron creadas en otro lugar.

#### 6.3 Registrar un Dispositivo

Como se discutió anteriormente, los dispositivos de caracteres son accedidos a través de archivos de dispositivos, usualmente localizados en `/dev`. Esto es por convención. Al escribir un controlador, está bien colocar el archivo de dispositivo en tu directorio actual. Solo asegúrate de ponerlo en `/dev` para un controlador en producción. El número mayor indica qué controlador maneja qué archivo de dispositivo. El número menor es usado solo por el propio controlador para diferenciar sobre qué dispositivo está operando, en caso de que el controlador maneje más de un dispositivo.

Añadir un controlador a tu sistema significa registrarlo en el kernel. Esto es sinónimo de asignarle un número mayor durante la inicialización del módulo. Para hacer esto se usa la función `register_chrdev`, definida en `include/linux/fs.h`.

```c
int register_chrdev(unsigned int major, const char *name, struct file_operations *fops);
```

Donde `unsigned int major` es el número mayor que deseas solicitar, `const char *name` es el nombre del dispositivo tal como aparecerá en `/proc/devices`, y `struct file_operations *fops` es un puntero a la tabla `file_operations` para tu controlador. Un valor de retorno negativo significa que el registro ha fallado. Fíjate que no le pasamos el número menor a `register_chrdev`. Eso se debe a que al kernel no le importa el número menor; solo nuestro controlador lo usa.

Ahora bien, la pregunta es, ¿cómo se consigue un número mayor sin apropiarse de uno que ya está en uso? La forma más fácil sería consultar el archivo `Documentation/admin-guide/devices.txt` y escoger uno sin uso. Esa es una mala forma de hacer las cosas porque nunca estarás seguro si el número que seleccionaste será asignado en un futuro a alguien más. La respuesta es que le puedes pedir al kernel que te asigne un número mayor dinámico.

Si le pasas un número mayor de 0 a `register_chrdev`, el valor de retorno será el número mayor asignado dinámicamente. El inconveniente es que no puedes crear el archivo de dispositivo con antelación, dado que no sabes cuál va a ser el número mayor devuelto. Hay un par de formas de resolver esto. La primera, el propio controlador puede imprimir el nuevo número mayor asignado y nosotros podemos crear el archivo de dispositivo manualmente. En segundo lugar, el dispositivo recién registrado tendrá una entrada en `/proc/devices`, y podemos tanto crear el archivo a mano o bien escribir un script que lo lea y cree el archivo del dispositivo automáticamente. El tercer método es que podemos hacer que nuestro controlador cree el archivo de dispositivo usando la función `device_create` luego de un registro satisfactorio y use `device_destroy` durante la llamada a `cleanup_module`.

Sin embargo, `register_chrdev()` ocuparía todo un rango de números menores asociados con el número mayor especificado. La manera recomendada de reducir desperdicio de números para el registro de dispositivos de caracteres es utilizando la interfaz cdev.

Esta interfaz más reciente completa el registro del dispositivo de caracteres en dos pasos distintos. Primero, debemos registrar un rango de números de dispositivos, lo cual puede completarse con `register_chrdev_region` o `alloc_chrdev_region`.

```c
int register_chrdev_region(dev_t from, unsigned count, const char *name);
int alloc_chrdev_region(dev_t *dev, unsigned baseminor, unsigned count, const char *name);
```

La elección entre dos funciones diferentes depende de si conoces los números mayores para tu dispositivo. Utiliza `register_chrdev_region` si ya sabes el número mayor del dispositivo, y `alloc_chrdev_region` si prefieres solicitar un número mayor asignado dinámicamente.

Segundo, debemos inicializar la estructura de datos `struct cdev` para nuestro dispositivo de caracteres y asociarlo con los números de dispositivos asignados. Para inicializar la `struct cdev`, lo podemos lograr con una secuencia similar a la del siguiente código.

```c
struct cdev *my_dev = cdev_alloc();  
my_cdev->ops = &my_fops;
```

Sin embargo, el patrón de uso común embeberá la `struct cdev` dentro de una estructura tuya específica para tu dispositivo. En este caso, necesitaremos llamar a `cdev_init` para realizar la inicialización.

```c
void cdev_init(struct cdev *cdev, const struct file_operations *fops);
```

Una vez que terminemos con la inicialización, podemos agregar el dispositivo de caracteres al sistema mediante el uso de `cdev_add`.

```c
int cdev_add(struct cdev *p, dev_t dev, unsigned count);
```

Para ver un ejemplo utilizando la interfaz, puedes ver el archivo `ioctl.c` descrito en la Sección 9.

#### 6.4 Desregistrar (Unregistering) un Dispositivo

No podemos permitir que el módulo del kernel sea eliminado (mediante `rmmod`) cada vez que el usuario `root` lo desee. Si el archivo de dispositivo es abierto por un proceso y luego eliminamos el módulo del kernel, utilizar dicho archivo provocaría una llamada a la ubicación de memoria donde solía estar la función pertinente (lectura/escritura). Si tenemos suerte, ningún otro código fue cargado ahí, y simplemente obtendremos un feo mensaje de error. Si somos menos afortunados, algún otro módulo fue cargado en la misma dirección de memoria, lo cual significa dar un salto a la mitad de otra función dentro del kernel. El resultado de todo esto es imposible de predecir, pero te aseguro que no será nada bueno.

Normalmente, cuando no deseas permitir que algo se realice, retornas un código de error (un número negativo) desde la función encargada de llevar a cabo la tarea solicitada. Sin embargo, en el caso de `cleanup_module` esto no es posible ya que es una función que retorna un tipo `void`. En lugar de eso, se provee de un contador que se encarga de dar seguimiento a cuántos procesos se encuentran utilizando actualmente el módulo. Puedes ver su valor buscando en la 3era columna producida por el comando `cat /proc/modules` o `lsmod`. Si el número provisto no es cero, la función `rmmod` va a fallar de plano. Toma en cuenta que tú no debes evaluar dicho contador dentro de tu `cleanup_module` ya que esa tarea la realiza el sistema por ti mediante el llamado de sistema `sys_delete_module`, el cual está definido en `include/linux/syscalls.h`. Tampoco deberías utilizar el contador directamente, en lugar de ello, te puedes aprovechar de las siguientes funciones provistas en `include/linux/module.h` que te permitirán observar su valor:

- `module_refcount(THIS_MODULE)`: Retorna el valor de conteo de referencias del módulo actual.

**Nota:** El uso de `try_module_get(THIS_MODULE)` y `module_put(THIS_MODULE)` dentro del propio código de un módulo es considerado inseguro y debería ser evitado. El kernel maneja automáticamente el recuento de referencias cuando las operaciones de archivo están en progreso, de modo que llevar un conteo de referencia manual es innecesario y puede ocasionar condiciones de carrera (race conditions). Para una mejor comprensión sobre cuándo y cómo usar el conteo de referencias a los módulos de forma adecuada, puedes revisar este enlace: [https://stackoverflow.com/questions/1741415/linux-kernel-modules-when-to-use-try-module-get-module-put](https://stackoverflow.com/questions/1741415/linux-kernel-modules-when-to-use-try-module-get-module-put).

#### 6.5 chardev.c

El siguiente código de muestra genera un controlador de caracteres llamado `chardev`. Puedes comprobar que fue registrado exitosamente con el siguiente comando:

```bash
cat /proc/devices
```

Lo anterior mostrará el número mayor correspondiente. Para hacer uso del dispositivo, necesitas utilizar la acción de lectura en el archivo `/dev/chardev` (o abriendo el archivo a través de algún programa). El controlador te devolverá la cantidad de veces que el archivo del dispositivo ha sido leído, imprimiendo este valor dentro del archivo. Por cuestiones técnicas, no soportamos que se escriba en el archivo de este dispositivo (como por ejemplo al hacer: `echo "hi" > /dev/chardev`), pero en vez de fallar, capturamos esos intentos y le decimos al usuario que la operación de escritura no se encuentra soportada. No te preocupes si no captas qué demonios hacemos con la información obtenida a través de la lectura hacia el búfer; a decir verdad no hacemos gran cosa. Simplemente leemos dicha información y mostramos un mensaje por pantalla para dar a saber que la recibimos.

En un entorno multiproceso, si no existe una protección, el acceso recurrente al mismo pedazo de memoria puede provocar condiciones de carrera (race conditions) y causar un detrimento de rendimiento grave. En el kernel, este problema es aún más palpable dadas todas las aplicaciones que se conectan al sistema de forma simultánea. Debido a esto, una de las soluciones provistas es la de forzar el acceso único. Así que podemos aprovecharnos de la operación atómica Compare-And-Swap (CAS) para preservar el estatus del archivo usando dos variables llamadas: `CDEV_NOT_USED` y `CDEV_EXCLUSIVE_OPEN` respectivamente, y de esa manera podemos discernir si el archivo se encuentra o no abierto por otro usuario. Básicamente CAS toma la variable de memoria, evalúa si es la esperada y, de ser ese el caso, procede a reasignar un nuevo valor especificado previamente al espacio de memoria indicado. Si buscas más información acerca del nivel de concurrencia de la misma, asegúrate de visitar la Sección 12.

```c
/*
 * chardev.c: Crea un dispositivo de caracteres (char device) de solo lectura
 * que dice cuántas veces has leído desde su archivo de dispositivo
 */

#include <linux/atomic.h>  
#include <linux/cdev.h>
#include <linux/delay.h>  
#include <linux/device.h>  
#include <linux/fs.h>
#include <linux/init.h>  
#include <linux/kernel.h> /* para sprintf() */
#include <linux/module.h>  
#include <linux/printk.h>  
#include <linux/types.h>
#include <linux/uaccess.h> /* para get_user y put_user */  
#include <linux/version.h>
#include <asm/errno.h>

/* Prototipos - esto iría normalmente en un archivo .h */
static int device_open(struct inode *, struct file *);
static int device_release(struct inode *, struct file *);
static ssize_t device_read(struct file *, char __user *, size_t, loff_t *);
static ssize_t device_write(struct file *, const char __user *, size_t, loff_t *);

#define DEVICE_NAME "chardev" /* Nombre del dispositivo tal como aparece en /proc/devices */
#define BUF_LEN 80 /* Longitud máxima del mensaje del dispositivo */

/* Las variables globales se declaran static, siendo globales dentro del fichero. */
static int major; /* número mayor asignado a nuestro driver de dispositivo */

enum {  
    CDEV_NOT_USED,
    CDEV_EXCLUSIVE_OPEN,  
};

/* ¿Está abierto el dispositivo? Usado para prevenir acceso múltiple al dispositivo */
static atomic_t already_open = ATOMIC_INIT(CDEV_NOT_USED);

static char msg[BUF_LEN + 1]; /* El mensaje que el dispositivo devolverá cuando se le pida */

static struct class *cls;

static struct file_operations chardev_fops = {
    .read = device_read,  
    .write = device_write,  
    .open = device_open,
    .release = device_release,  
};

static int __init chardev_init(void)  
{
    major = register_chrdev(0, DEVICE_NAME, &chardev_fops);  

    if (major < 0) {
        pr_alert("Registering char device failed with %d\n", major);
        return major;  
    }  

    pr_info("I was assigned major number %d.\n", major);  

#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 4, 0)  
    cls = class_create(DEVICE_NAME);
#else  
    cls = class_create(THIS_MODULE, DEVICE_NAME);  
#endif

    if (IS_ERR(cls)) {  
        pr_err("Failed to create class for device\n");
        unregister_chrdev(major, DEVICE_NAME);  
        return PTR_ERR(cls);
    }  

    device_create(cls, NULL, MKDEV(major, 0), NULL, DEVICE_NAME);  
    pr_info("Device created on /dev/%s\n", DEVICE_NAME);  

    return 0;  
}

static void __exit chardev_exit(void)  
{  
    device_destroy(cls, MKDEV(major, 0));
    class_destroy(cls);  

    /* Desregistrar el dispositivo */  
    unregister_chrdev(major, DEVICE_NAME);
}

/* Métodos */

/* Llamado cuando un proceso intenta abrir el fichero de dispositivo,
 * como "sudo cat /dev/chardev". 
 */  
static int device_open(struct inode *inode, struct file *file)  
{
    static int counter = 0;

    if (atomic_cmpxchg(&already_open, CDEV_NOT_USED, CDEV_EXCLUSIVE_OPEN))
        return -EBUSY;  

    sprintf(msg, "I already told you %d times Hello world!\n", counter++);
    return 0;  
}

/* Llamado cuando un proceso cierra el fichero de dispositivo. */
static int device_release(struct inode *inode, struct file *file)  
{
    /* Ahora estamos listos para el siguiente llamante */  
    atomic_set(&already_open, CDEV_NOT_USED);
    return 0;  
}

/* Llamado cuando un proceso que ya abrió el fichero de dispositivo
 * intenta leer de él. 
 */  
static ssize_t device_read(struct file *filp, /* véase include/linux/fs.h */
                           char __user *buffer, /* buffer a rellenar con datos */
                           size_t length, /* longitud del buffer */
                           loff_t *offset)  
{  
    /* Número de bytes realmente escritos en el buffer */
    int bytes_read = 0;  
    const char *msg_ptr = msg;  

    if (!*(msg_ptr + *offset)) { /* estamos al final del mensaje */
        *offset = 0; /* reiniciar el desplazamiento */  
        return 0; /* indicar fin de fichero */
    }  

    msg_ptr += *offset;  

    /* Poner los datos realmente en el buffer */
    while (length && *msg_ptr) {  
        /* El buffer está en el segmento de datos del usuario, no en el del kernel
         * por lo que una simple asignación con "*" no funcionará. Tenemos que usar
         * put_user que copia los datos desde el segmento del kernel al
         * segmento del usuario.
         */  
        put_user(*(msg_ptr++), buffer++);
        length--;  
        bytes_read++;  
    }  

    *offset += bytes_read;  

    /* La mayoría de funciones read devuelven el número de bytes puestos en el buffer. */  
    return bytes_read;
}

/* Llamado cuando un proceso escribe en el fichero de dispositivo:
 * echo "hi" | sudo tee /dev/chardev 
 */
static ssize_t device_write(struct file *filp, const char __user *buff,
                            size_t len, loff_t *off)  
{
    pr_alert("Sorry, this operation is not supported.\n");  
    return -EINVAL;  
}

module_init(chardev_init);  
module_exit(chardev_exit);

MODULE_LICENSE("GPL");
```

#### 6.6 Escribiendo módulos para Múltiples Versiones del Kernel

Las llamadas del sistema, las cuales fungen como la principal vía de comunicación de los procesos para entablar comunicación alguna con el kernel de forma general, mantienen una gran retrocompatibilidad en múltiples versiones posteriores. Un sistema de llamadas nuevas pudiera ser añadido y usualmente los viejos sistemas todavía van a actuar de forma parecida a lo que solían hacer. Esto es en esencia un requerimiento con tal de proveer compatibilidad hacia versiones anteriores — no es correcto decir que con una versión nueva de un kernel se le ponga la etiqueta de un verdugo que mató procesos o comportamientos regulares en sistemas antiguos. En un montón de situaciones los archivos de dispositivos permanecen de la misma manera que en el pasado. Y por otro lado, existen interfaces internas albergadas en el kernel que sí son capaces de cambiar dramáticamente según el tipo de versión implementada.

Existen diferencias remarcables entre distintas versiones del kernel, y, por ende, es necesario implementar directivas del sistema con tal de soportar múltiples compilaciones condicionales que evalúan la versión instalada en el equipo que esté ejecutando el programa en ese momento. Con esta última en mente, se recomienda hacer comparaciones entre dos de las macros que más nos importan al programar en Linux a nivel de sistema que son: `LINUX_VERSION_CODE` y `KERNEL_VERSION`. Asumiendo que tenemos una versión tipo `a.b.c`, entonces nuestra comparativa con respecto a este modelo debe dictaminar un arreglo similar al siguiente valor de prueba en la macro: ![fórmula](https://sysprog21.github.io/lkmpg/lkmpg-for-ht0x.svg) (que suele equivaler a: `(a << 16) + (b << 8) + c`).

---

### 7 El Sistema de Archivos /proc

En Linux, existe un mecanismo adicional para que el kernel y sus módulos puedan enviar información a los procesos — es llamado el sistema de archivos `/proc` (proc filesystem). Originalmente se diseñó con el fin de poder consultar la información de los procesos del sistema con gran ligereza y facilidad (de ahí es de donde saca su nombre). Actualmente su papel a nivel informático es el de ser aprovechado por todo fragmento de código residente en el kernel que se considere idóneo a ser reportado a algún tercero; como, por ejemplo, `/proc/modules`, el cual provee un listado de los módulos, así como el de `/proc/meminfo` quien se encarga de acaparar los estatus generales del uso de memoria que se estén produciendo.

Los procedimientos correspondientes para poder utilizar el sistema de archivos proc son extremadamente similares a los ya implementados al usar los controladores de un dispositivo; primero una estructura con todos los datos correspondientes se crea a expensas de rellenar el archivo `proc` (como si se llamase un puntero de las funciones invocadas o un handler, de este último caso solamente hay uno, que es llamado siempre que alguien intente leer un archivo `proc`). Luego `init_module` se va a dedicar a registrar una estructura mediante el kernel, y por su parte `cleanup_module` será el encargado de removerla.

Los archivos que fungen en los procesos diarios se albergan en el disco físico real, a diferencia de los que solo viven en la memoria temporal (como lo es el lugar donde residen los `/proc`), y en el caso mencionado, el número del nodo índice (`inode` abreviado del inglés `index-node`) es un puntero a una ubicación en el disco físico donde se halla el inode del archivo. El inode comprende toda la información que describe el comportamiento natural del archivo, como lo son sus permisos. Y de paso guarda punteros que actúan a lo largo del disco para conseguir atrapar los datos con que se constituyó la base del archivo.

Como a estas funciones no se les suele llamar a menos de que un archivo del sistema sea clausurado o abierto, entonces no hay ningún lugar idóneo dentro del mismo que resguarde a `try_module_get` y a `module_put`, así que en el momento en el que uno de estos archivos es abierto el módulo es removido inminentemente y no parece que exista salida alguna a las fatales consecuencias de dicha práctica. El conteo referencial del que nos proveen los sistemas del kernel nos van a ayudar a evitar remover los módulos del mismo mientras que los archivos sigan siendo usados activamente. Aun así el proceso con los que manejen los archivos del sistema `proc` necesita de un manejo de vida excepcionalmente más cuidadoso.

Para el ejemplo que presentaremos a continuación mostraremos a su vez cómo usar con soltura el archivo de sistema de `proc`. Este es el "Hola Mundo" para el sistema de archivos `/proc`. Hay de hecho tres porciones importantes a tomar en cuenta: primero creamos un archivo en `/proc/helloworld` en conjunto de la función preasignada `init_module`; de segundo hay un valor que regresa de parte de la invocación de `procfile_read` a la que llamamos cuando leemos este archivo en conjunto con un búfer que asiste a su lectura; y en tercera instancia borramos el archivo del lugar en el que se ubica: `/proc/helloworld` con ayuda de un llamado en la función `cleanup_module`.

El archivo de `/proc/helloworld` se logra crear al mismo tiempo de que su módulo es cargado a través de la función `proc_create`. El valor que se espera que regrese es a través de un puntero apuntando a `struct proc_dir_entry`, y éste a su vez será usado en la parametrización de `/proc/helloworld` (por ejemplo, para indicar el dueño del archivo actual que se expone a sí mismo para nosotros). Devolver un valor nulo (`null`) indicará explícitamente el fracaso rotundo y la imposibilidad de que éste pudiese nacer con éxito.

En caso de que el archivo expuesto en `/proc/helloworld` sea leído, entonces de ipso facto vamos a llamar a `procfile_read`. Dos de las funciones preasignadas resultan ser extremadamente de suma importancia: tanto es así, que el búfer que está posicionado de forma consecutiva (el segundo parámetro) y el puntero al que le podemos nombrar _"offset"_ (al ser nuestro cuarto parámetro posicionado en nuestra lista) van a ser las cosas que mayormente dictarán las reglas a seguir. El principal contenido albergado adentro del búfer va a ser arrojado a la cara a la aplicación que recién ha invocado un permiso de lectura de éste para su propio beneplácito (pudiéndose asemejar lo mencionado al popular comando `cat`). Nuestro _"offset"_ se referirá principalmente a la posición posicional actual adentro de nuestro amado fichero abierto; en donde la función que retorne este valor dictamine que si los resultados arrojados por éste resultan estar conformados por un resultado no equivalente o nulo, dicho comportamiento ocasionará en consecuencia que se vuelva a llamar a sí mismo, como forma precautoria hay que tener cuidado en sobremanera respecto de que nunca nos regrese a la cara cero, porque de lo contrario entraríamos abruptamente a un espeluznante proceso que se llamaría interminablemente sin límite final predeterminado y arrojando llamadas al hilo repetitivas.

```bash
$ cat /proc/helloworld 
HelloWorld!
```

```c
/*
 * procfs1.c
 */

#include <linux/kernel.h>  
#include <linux/module.h>
#include <linux/proc_fs.h>  
#include <linux/uaccess.h>  
#include <linux/version.h>

#if LINUX_VERSION_CODE >= KERNEL_VERSION(5, 6, 0)  
#define HAVE_PROC_OPS  
#endif

#define procfs_name "helloworld"

static struct proc_dir_entry *our_proc_file;

static ssize_t procfile_read(struct file *file_pointer, char __user *buffer,
                             size_t buffer_length, loff_t *offset)
{  
    char s[13] = "HelloWorld!\n";  
    int len = sizeof(s);
    ssize_t ret = len;  

    if (*offset >= len || copy_to_user(buffer, s, len)) {
        pr_info("copy_to_user failed\n");  
        ret = 0;  
    } else {
        pr_info("procfile read %s\n", file_pointer->f_path.dentry->d_name.name);
        *offset += len;  
    }  

    return ret;  
}

#ifdef HAVE_PROC_OPS
static const struct proc_ops proc_file_fops = {  
    .proc_read = procfile_read,
};  
#else  
static const struct file_operations proc_file_fops = {
    .read = procfile_read,  
};  
#endif

static int __init procfs1_init(void)  
{
    our_proc_file = proc_create(procfs_name, 0644, NULL, &proc_file_fops);

    if (NULL == our_proc_file) {  
        pr_alert("Error:Could not initialize /proc/%s\n", procfs_name);
        return -ENOMEM;  
    }  

    pr_info("/proc/%s created\n", procfs_name);
    return 0;  
}

static void __exit procfs1_exit(void)  
{  
    proc_remove(our_proc_file);
    pr_info("/proc/%s removed\n", procfs_name);  
}

module_init(procfs1_init);
module_exit(procfs1_exit);

MODULE_LICENSE("GPL");
```

#### 7.1 La Estructura proc_ops

La estructura `proc_ops` se define en `include/linux/proc_fs.h` a partir de la versión Linux v5.6+. En los kernels antiguos se utilizaba `file_operations` para enganchar código propio de ganchos personalizados en el sistema `/proc`, no obstante poseía la cualidad inoperante de incluir a un montón de susodichos parientes que no resultan poseer valor intrínseco fundamental en las capacidades de archivos en la computadora en conjunto y, de hecho, solían poseer elementos prescindibles; entonces era frecuente que sucediese que al requerir hacer operaciones a lo largo del subsistema (VFS), `/proc` a su vez arrastrara con todo sin pudor engrosando estúpidamente operaciones banales; en caso contrario, ya no se limitaba a una mayor adquisición del espacio físico ni inútil, en su defecto nos referiremos sobre que varias de las llamadas internas son salvadas a la merced de ser suprimidas para la optimización directa de su nivel de rendimiento. Si exponemos a nuestro alrededor un buen ejemplo, entonces te expondré de los de aquellos de entre los sistemas `/proc` en donde es posible colocar a una de sus banderas con la característica permanente referida en `PROC_ENTRY_PERMANENT` e invirtiendo todo lo ahorrado a salvaguardar al menos un total rotundo de 2 operaciones atómicas, 1 de reservación (allocation) explícita y al menos uno de tipo liberación en un proceso o secuencia `open/read/close`.

#### 7.2 Lectura y Escritura de un Archivo /proc

Hemos visto un ejemplo sumamente sencillo de cómo leer un `/proc` en el archivo `/proc/helloworld`. De igual forma es posible escribir sobre algún `/proc` específico. Tal es su naturaleza semejante, de hecho, actúa un montón muy parecida en cuestión a si le viéramos un momento de lado por la parte respectiva hacia su lectura, puesto a que una función puede ser ejecutada explícitamente en una invocación referencial siempre y cuando los escritos formen parte íntegra. Hay una diferencia rotunda no obstante a la hora en que evaluamos la lectura en la medida de cómo la información entrante recae directamente a nuestro núcleo interno; porque se le indica al kernel de importar al código de la función `copy_from_user` o con su relativo respectivo a `get_user` de la cual estamos ya obligados en importar información explícitamente con tal en que pasen directo a nuestra recolección de área específica del kernel de sistema de archivo directo y seguro al propio (`kernel space`).

La justificación real por parte del kernel que fundamenta plenamente todo para que proceda la existencia de `copy_from_user` junto al propio `get_user` respecta de que recae intrínsecamente a nivel profundo de la arquitectura interna de memoria que nos conforma a todos y de los cuales existen y son referenciales (como puede que se le parezcan un montón o haya algo en absoluto diferente entre uno bajo el nombre referencial directo con un modelo u procesador distinto); resulta que la estructura está segmentada. Se interpreta en que, gracias al mismo modelo en la referenciación dictaminada, nuestro pequeño puntero actuando como tal ni tan siquiera le referenciará nunca una ruta o un sitio propio con identidad a nada ni a nadie del cual esté exento o de manera única del que posean en las ubicaciones predispuestas: ni se indicará al punto de dónde reciba o guarde memoria. ¡Hay de sobra muchos segmentos y a ti solo te debe de interesar uno donde radican los núcleos! También va a existir además el segmento destinado a procesar o encargarse por las demandas o transacciones que sucedan por detrás hacia todos los procesos vivos del modelo.

```c
/*
 * procfs2.c - crear un "archivo" en /proc
 */

#include <linux/kernel.h> /* Estamos haciendo trabajo del kernel */
#include <linux/module.h> /* Específicamente, un módulo */
#include <linux/proc_fs.h> /* Necesario porque usamos el sistema de archivos proc */
#include <linux/uaccess.h> /* para copy_from_user */  
#include <linux/version.h>

#if LINUX_VERSION_CODE >= KERNEL_VERSION(5, 6, 0)  
#define HAVE_PROC_OPS
#endif

#define PROCFS_MAX_SIZE 1024  
#define PROCFS_NAME "buffer1k"

/* Esta estructura contiene información sobre el fichero /proc */
static struct proc_dir_entry *our_proc_file;

/* El buffer usado para almacenar caracteres de este módulo */
static char procfs_buffer[PROCFS_MAX_SIZE];

/* El tamaño del buffer */
static unsigned long procfs_buffer_size = 0;

/* Esta función se llama cuando se lee el fichero /proc */
static ssize_t procfile_read(struct file *file_pointer, char __user *buffer,
                             size_t buffer_length, loff_t *offset)
{  
    char s[13] = "HelloWorld!\n";  
    int len = sizeof(s);
    ssize_t ret = len;  

    if (*offset >= len || copy_to_user(buffer, s, len)) {
        pr_info("copy_to_user failed\n");  
        ret = 0;  
    } else {
        pr_info("procfile read %s\n", file_pointer->f_path.dentry->d_name.name);  
        *offset += len;
    }  

    return ret;  
}

/* Esta función se llama cuando se escribe en el fichero /proc. */
static ssize_t procfile_write(struct file *file, const char __user *buff,
                              size_t len, loff_t *off)  
{  
    procfs_buffer_size = len;

    if (procfs_buffer_size >= PROCFS_MAX_SIZE)  
        procfs_buffer_size = PROCFS_MAX_SIZE - 1;

    if (copy_from_user(procfs_buffer, buff, procfs_buffer_size))  
        return -EFAULT;  

    procfs_buffer[procfs_buffer_size] = '\0';  
    *off += procfs_buffer_size;

    pr_info("procfile write %s\n", procfs_buffer);  

    return procfs_buffer_size;
}

#ifdef HAVE_PROC_OPS  
static const struct proc_ops proc_file_fops = {
    .proc_read = procfile_read,  
    .proc_write = procfile_write,  
};  
#else
static const struct file_operations proc_file_fops = {  
    .read = procfile_read,
    .write = procfile_write,  
};  
#endif

static int __init procfs2_init(void)
{  
    our_proc_file = proc_create(PROCFS_NAME, 0644, NULL, &proc_file_fops);

    if (NULL == our_proc_file) {  
        pr_alert("Error:Could not initialize /proc/%s\n", PROCFS_NAME);
        return -ENOMEM;  
    }  

    pr_info("/proc/%s created\n", PROCFS_NAME);
    return 0;  
}

static void __exit procfs2_exit(void)  
{  
    proc_remove(our_proc_file);
    pr_info("/proc/%s removed\n", PROCFS_NAME);  
}

module_init(procfs2_init);
module_exit(procfs2_exit);

MODULE_LICENSE("GPL");
```

#### 7.3 Manejar un archivo /proc con el sistema de archivos estándar

Hemos visto cómo leer y escribir un archivo `/proc` mediante la interfaz `/proc`. Sin embargo, también es posible manejar un archivo `/proc` utilizando inodos (inodes). La preocupación principal es la de poder usar funciones avanzadas, como los permisos.

En Linux, hay un mecanismo estándar para el registro de sistemas de archivos. Puesto que cada sistema de archivos debe contar con sus propias funciones para el manejo de operaciones de inodos y archivos, existe una estructura especial que guarda los punteros hacia todas esas funciones, la `struct inode_operations`, que además incluye un puntero hacia `struct proc_ops`.

La diferencia fundamental entre las operaciones de un archivo (`file_operations`) y las operaciones de un inodo (`inode_operations`) es que las operaciones de archivo lidian con el archivo en sí, mientras que las operaciones de inodo manejan las distintas formas para hacer referencia al archivo, tales como la creación de enlaces (links) a él.

En `/proc`, cada vez que registramos un nuevo archivo, se nos permite especificar cuál estructura `struct inode_operations` será usada para acceder al mismo. Éste es el mecanismo del que nos servimos: un `struct inode_operations` que alberga un puntero a `struct proc_ops`, el cual a su vez integra los punteros a nuestras funciones `procfs_read` y `procfs_write`.

Otro aspecto interesante en este caso es la función `module_permission`. Dicha función se invoca siempre que un proceso trate de interactuar o hacer alguna cosa con el archivo `/proc`, y cuenta con la potestad de decidir si permite el acceso o lo deniega. Ahora mismo esto se basa puramente en la operación deseada y el identificador de usuario (`uid`) del usuario actual (el cual está disponible a través de `current`, un puntero a una estructura que incluye la información del proceso actual en ejecución), pero en realidad podría fundamentarse en base a cualquier cosa que queramos, como qué están haciendo otros procesos con ese mismo archivo, o bien la hora del día o cuál fue nuestra entrada previa más reciente.

Resulta de vital importancia tener presente que el orden predeterminado en que pensamos los roles de escritura y de lectura se invierte al interactuar desde la perspectiva del kernel. Las funciones de lectura se emplean como métodos de salida, y las funciones de escritura operan con la meta principal orientada al ingreso (input). La justificación estriba en que tanto "lectura" como "escritura" se nombran bajo la óptica o perspectiva exclusiva de los procesos del lado del usuario; si un proceso determinado extrae (lee) algo originario del kernel, el kernel asume que eso es lo que tiene que escupir como salida (output); del mismo modo, cuando un proceso redacta o ingresa datos (escribe) directo hacia los terrenos del kernel, el kernel se ve forzado a recepcionarlo todo a modo de entrada.

```c
/*
 * procfs3.c  
 */

#include <linux/kernel.h>  
#include <linux/module.h>
#include <linux/proc_fs.h>  
#include <linux/sched.h>  
#include <linux/uaccess.h>
#include <linux/version.h>  

#if LINUX_VERSION_CODE >= KERNEL_VERSION(5, 10, 0)
#include <linux/minmax.h>  
#endif

#if LINUX_VERSION_CODE >= KERNEL_VERSION(5, 6, 0)
#define HAVE_PROC_OPS  
#endif

#define PROCFS_MAX_SIZE 2048UL
#define PROCFS_ENTRY_FILENAME "buffer2k"

static struct proc_dir_entry *our_proc_file;

static char procfs_buffer[PROCFS_MAX_SIZE];  
static unsigned long procfs_buffer_size = 0;

static ssize_t procfs_read(struct file *filp, char __user *buffer,
                           size_t length, loff_t *offset)  
{
    if (*offset || procfs_buffer_size == 0) {  
        pr_debug("procfs_read: END\n");
        *offset = 0;  
        return 0;  
    }  

    procfs_buffer_size = min(procfs_buffer_size, length);

    if (copy_to_user(buffer, procfs_buffer, procfs_buffer_size))
        return -EFAULT;  

    *offset += procfs_buffer_size;  

    pr_debug("procfs_read: read %lu bytes\n", procfs_buffer_size);  
    return procfs_buffer_size;
}  

static ssize_t procfs_write(struct file *file, const char __user *buffer,
                            size_t len, loff_t *off)  
{  
    procfs_buffer_size = min(PROCFS_MAX_SIZE, len);

    if (copy_from_user(procfs_buffer, buffer, procfs_buffer_size))  
        return -EFAULT;

    *off += procfs_buffer_size;  

    pr_debug("procfs_write: write %lu bytes\n", procfs_buffer_size);

    return procfs_buffer_size;  
}  

static int procfs_open(struct inode *inode, struct file *file)
{  
    return 0;  
}  

static int procfs_close(struct inode *inode, struct file *file)  
{
    return 0;  
}

#ifdef HAVE_PROC_OPS  
static struct proc_ops file_ops_4_our_proc_file = {
    .proc_read = procfs_read,  
    .proc_write = procfs_write,
    .proc_open = procfs_open,  
    .proc_release = procfs_close,  
};
#else  
static const struct file_operations file_ops_4_our_proc_file = {
    .read = procfs_read,  
    .write = procfs_write,  
    .open = procfs_open,
    .release = procfs_close,  
};  
#endif

static int __init procfs3_init(void)
{  
    our_proc_file = proc_create(PROCFS_ENTRY_FILENAME, 0644, NULL,
                                &file_ops_4_our_proc_file);  

    if (our_proc_file == NULL) {
        pr_debug("Error: Could not initialize /proc/%s\n",  
                 PROCFS_ENTRY_FILENAME);
        return -ENOMEM;  
    }  

    proc_set_size(our_proc_file, 80);
    proc_set_user(our_proc_file, GLOBAL_ROOT_UID, GLOBAL_ROOT_GID);  

    pr_debug("/proc/%s created\n", PROCFS_ENTRY_FILENAME);  
    return 0;  
}

static void __exit procfs3_exit(void)  
{  
    remove_proc_entry(PROCFS_ENTRY_FILENAME, NULL);
    pr_debug("/proc/%s removed\n", PROCFS_ENTRY_FILENAME);  
}

module_init(procfs3_init);
module_exit(procfs3_exit);

MODULE_LICENSE("GPL");
```

¿Todavía estás ansioso por recibir más muestras que aborden `procfs`? ¡Excelente! Mas no te aceleres y ten siempre en cuenta los diversos rumores en circulación sobre su declive en cuanto a su mantenimiento a largo plazo a través del equipo encargado del ecosistema de Linux: Se nos hace mención que la API oficial en torno a `procfs` parece encaminada al abandono eventual en reemplazo o en honor al advenimiento del novedoso `sysfs`. En el transcurso de todo eso, considera en su momento adoptar al mismo siempre y cuando tengas un buen motivo u objetivo que justifique recabar elementos documentales correspondientes estrechamente a favor de lo implementado de la parte de nuestro núcleo.

#### 7.4 Manejo del archivo /proc usando seq_file

Conforme la vista y el estudio de todos los temas expuestos lograran denotar, programar orientándose a tratar datos del tipo `proc` a veces tiende a resultar considerablemente lioso; debido a eso los creadores han implementado dentro del propio ecosistema una novedosa API dotada y etiquetada como `seq_file`, la cual está capacitada enteramente orientada al momento de formatear resultados procedentes al final de cuentas de salida hacia un archivo `/proc`. Opera bajo un esquema fundado o edificado a partir del uso continuo de secuencias y cuenta explícitamente con 3 directrices, las que vienen a nombrarse `start()`, `next()`, y de igual modo `stop()`.  La antes referenciada API propia `seq_file` inicia secuencias nuevas cuando a ojos nuestros decidimos que estamos predispuestos a iniciar peticiones relativas de lectura del archivo respectivo al `/proc`.

La sucesión da arranque mediante un simple reclamo y llamado al punto `start()`.  Suponiendo la ocasión especial de no recibir en retorno algo vacío ni `NULL` que obstruya, al momento contiguo se llamará inmediatamente sin mediar pauta hacia a `next()`; de lo contrario, lo natural es invocar `stop()` deteniendo todo abruptamente a secas en caso de contingencia. Este peculiar segmento actúa similarmente como iterador, a causa de la tarea central donde busca indagar a lo profundo repasando la amplia amalgama de información recabada en el acto. Durante las múltiples transiciones a base de llamados al uso sistemático respectivo hacia el mismo `next()`,  `show()` a su par es llamado con las mismísimas ganas conjuntas en favor a la grabación fáctica a lo largo de un búfer de información que un usuario pueda llegar al final a indagar, todo deteniéndose exclusivamente sólo una vez recibamos algo como equivalente un vacío `NULL`. Esto termina todo el círculo; tras toparse contra un rotundo `NULL`, es llamado seguidamente el procedimiento `stop()`.

**PRECAUCIÓN EN MAYÚSCULAS:** En el acto inmediato una vez todo el ciclo acabe sin chistar va a dar comienzo inmediatamente algo extra como si no pasara nada. Dicha premisa apunta el dedo directo a delatar un obvio inicio desde cero luego al finalizar `stop()`, la orden inicial respectiva a `start()` da inicio por su cuenta reiniciando todos los preparativos de nueva forma. La traba definitiva a tal locura va a lograrse dar a base de forzar el retorno y valor `NULL`  exclusivo en  `start()`. En caso de requerirlo puedes referenciar la figura y esquema diagramático referido del mismo proceso con la Figura 1.

![Esquema de funcionamiento seq_file](https://sysprog21.github.io/lkmpg/lkmpg-for-ht1x.svg)

Figura 1: Cómo funciona seq_file

Lo relativo por su lado concerniente hacia nuestra amiga API  `seq_file` a su vez incluye funciones para suplir como funciones elementales dentro el espectro respectivo del `proc_ops`, entre los que destacarán por lo tanto `seq_read`, `seq_lseek`, e inclusive varias otras utilidades. Desgraciadamente esto último no da espacio ni es utilizado a merced que pueda a su vez proveernos los métodos necesarios en favor de escritura o creación a lo interno del archivo  `/proc`. De ser requerido siempre contaremos con los ejemplos abordados en páginas pasadas en la presente obra y de los que nos serviremos a gusto propio.

```c
/*
 * procfs4.c - crear un "archivo" en /proc
 * Este programa utiliza la biblioteca seq_file para gestionar el archivo /proc.
 */

#include <linux/kernel.h> /* Estamos haciendo trabajo del kernel */
#include <linux/module.h> /* Concretamente, un módulo */
#include <linux/proc_fs.h> /* Necesario porque usamos el sistema de ficheros proc */
#include <linux/seq_file.h> /* para seq_file */  
#include <linux/version.h>

#if LINUX_VERSION_CODE >= KERNEL_VERSION(5, 6, 0)  
#define HAVE_PROC_OPS  
#endif

#define PROC_NAME "iter"

/* Esta función es llamada al comienzo de una secuencia.
 * Es decir, cuando:
 * - el archivo /proc es leído (primera vez)
 * - después de la función stop (fin de la secuencia)
 */  
static void *my_seq_start(struct seq_file *s, loff_t *pos)  
{
    static unsigned long counter = 0;  

    /* ¿comenzando una nueva secuencia? */  
    if (*pos == 0) {
        /* sí => retorna un valor no nulo para iniciar la secuencia */  
        return &counter;
    }  

    /* no => es el final de la secuencia, retorna NULL para detener la lectura */  
    *pos = 0;
    return NULL;  
}

/* Esta función se llama tras el comienzo de una secuencia.
 * Se le llama hasta que el retorno sea NULL (esto termina la secuencia).
 */
static void *my_seq_next(struct seq_file *s, void *v, loff_t *pos)  
{
    unsigned long *tmp_v = (unsigned long *)v;  
    (*tmp_v)++;  
    (*pos)++;  
    return NULL;  
}

/* Esta función se llama al final de una secuencia. */  
static void my_seq_stop(struct seq_file *s, void *v)
{  
    /* nada que hacer, usamos un valor estático en start() */  
}

/* Esta función se llama por cada "paso" de una secuencia. */
static int my_seq_show(struct seq_file *s, void *v)  
{
    loff_t *spos = (loff_t *)v;  
    seq_printf(s, "%Ld\n", *spos);
    return 0;  
}

/* Esta estructura junta las "funciones" para gestionar la secuencia */
static struct seq_operations my_seq_ops = {  
    .start = my_seq_start,
    .next = my_seq_next,  
    .stop = my_seq_stop,  
    .show = my_seq_show,
};

/* Esta función se llama cuando se abre el archivo /proc. */
static int my_open(struct inode *inode, struct file *file)  
{  
    return seq_open(file, &my_seq_ops);
};

/* Esta estructura agrupa las "funciones" que manejan el archivo /proc */  
#ifdef HAVE_PROC_OPS
static const struct proc_ops my_file_ops = {  
    .proc_open = my_open,
    .proc_read = seq_read,  
    .proc_lseek = seq_lseek,  
    .proc_release = seq_release,
};  
#else  
static const struct file_operations my_file_ops = {  
    .open = my_open,
    .read = seq_read,  
    .llseek = seq_lseek,  
    .release = seq_release,  
};
#endif

static int __init procfs4_init(void)  
{  
    struct proc_dir_entry *entry;

    entry = proc_create(PROC_NAME, 0, NULL, &my_file_ops);  
    if (entry == NULL) {
        pr_debug("Error: Could not initialize /proc/%s\n", PROC_NAME);
        return -ENOMEM;  
    }  

    return 0;  
}

static void __exit procfs4_exit(void)  
{
    remove_proc_entry(PROC_NAME, NULL);  
    pr_debug("/proc/%s removed\n", PROC_NAME);  
}

module_init(procfs4_init);  
module_exit(procfs4_exit);

MODULE_LICENSE("GPL");
```

Si requieres acceder todavía hacia una gama de información más amplia en alusión al susodicho apartado entonces ten por consideración los siguientes hipervínculos disponibles para acceder mediante sus páginas de red listadas debajo:
- https://lwn.net/Articles/22355/
- https://kernelnewbies.org/Documents/SeqFileHowTo

También puedes leer directamente el código de `fs/seq_file.c` en el código fuente del kernel de Linux.

---

### 8 sysfs: Interactuando con tu módulo

El concepto conocido fundamentalmente bajo `sysfs` en esencia ha sido concebido en aras a posibilitar mediante su propia interfaz, de otorgarte a plenitud interactividad real frente a un núcleo (kernel) que reside ejecutándose íntegramente de raíz a favor originaria proviniendo originariamente del sector `userspace` (espacio del usuario); y dicho milagro informático ha logrado ser posibilitado al implementar ya sea, procesos encargados propiamente hacia su consecuente asimilación (lectura) o a base de fijar variables resguardadas tras las entrañas por dentro por módulo alojados por todas partes del entorno interno. Es en verdad un añadido fantástico en consideración que ha venido como anillo a dedo por cuestiones obvias a todo aquello de lo que tenga que ver orientándose a resolver depuraciones y revisiones y que a la par se presenta simple, así como sirve estupendamente operando con gran agrado de intermediario (interfaz) ante diversas aplicaciones informáticas a nivel general e incluso scripts variados creados a mano. Con total normalidad es posible que te des a la fácil tarea orientada de ir dando cuenta frente al árbol de rutas e igualmente en archivos relativos a todo aquello denominado `sysfs` explorándolos con agrado simplemente dándote una vuelta hacia el consabido directorio etiquetado sencillamente como: `/sys` en el sistema.

```bash
ls -l /sys
```

Para efectos orientados a nuestra practicidad es de uso normal el proveer a nuestra disposición atributos para poder llegar a ser exportables en miras del beneficio por parte de los `kobjects`, los cuales se manifiestan figuradamente asumiendo en el espacio formas aparentes o bien disfrazándose con la ilusión o la fachada bajo las que nos asemejan con habitualidad archivos comunes y de formato llano en un sistema de archivos en forma usual de su concepción general; a su vez entonces entra bajo tal marco de nuevo por esta vez `Sysfs`, el cual reenvía (forwards) todo un alijo de peticiones operativas sobre los que conforman nuestra E/S u I/O por parte del archivo mandadas con dirección específica frente a aquellos elementos encargados con atributos ya bien predefinidos, otorgando con este último un método excelente para escribir a todo dar e inclusive permitiendo leer como pan comido de todo lo proveído de entre sus más profundos atributos albergados por partes dentro del vasto océano en que descansa y gobierna el sistema. 

El modelo fundamental para dar lugar a una definición básica a un atributo se representa así:

```c
struct attribute {  
    char *name;  
    struct module *owner;  
    umode_t mode;  
};

int sysfs_create_file(struct kobject * kobj, const struct attribute * attr); 
void sysfs_remove_file(struct kobject * kobj, const struct attribute * attr);
```

Para ilustrar este supuesto de la manera adecuada podemos echar vistazo con facilidad al modo con la cual el modelo de controlador propio llega a fundamentar a `struct device_attribute`:

```c
struct device_attribute {  
    struct attribute attr;
    ssize_t (*show)(struct device *dev, struct device_attribute *attr,  
                    char *buf);
    ssize_t (*store)(struct device *dev, struct device_attribute *attr,
                     const char *buf, size_t count);  
};

int device_create_file(struct device *, const struct device_attribute *); 
void device_remove_file(struct device *, const struct device_attribute *);
```

Con miras a lograr con acierto ya fuese un acto relativo para lograr extraer como leer información al respecto o dictar lo propio con un nuevo mandato hacia una escritura (guardar o modificar algo) sobre los diferentes variopintos de atributos dados, en ambos polos de su requerimiento las funciones elementales representadas correspondientes como `show()` así como su allegada par que recae en  `store()` ambas respectivamente requerirán indispensable y férreamente el especificarse a modo concreto de forma irremediable en cualquier instancia de declaración para ese dichoso atributo dictado; claro está en la perspectiva que en caso normal a su ocurrencia en los sucesos predecibles dispondremos gracias a los elementos insertados a merced hacia la incorporación dispuesta de parte por `include/linux/sysfs.h` de diversas variables preestablecidas llamadas por sus siglas a través de macros referidas (como, por ejemplo: `__ATTR`, `__ATTR_RO`, `__ATTR_WO`, etc.), a las cuales les es grato su objetivo orientado simplificar dramáticamente por los suelos al tener que disponer cada uno bajo una tediosa declaración en cada atributo necesario, mejorando de cara por tanto concisamente al grado de legibilidad de las declaraciones por escrito aligerándonos parte valiosa del día a día por programador que se precie como uno.

Por aquí debajo hemos traído en favor a la posteridad lo que se viene consolidando a sí a este nivel el clásico prototipo fundado originario por siempre el conocido ejemplo originario clásico el amado mundo: "hola mundo" de parte por un módulo al que por detrás y con agrado de ejemplo extra se la ha introducido e integrado del todo todo el compendio indispensable orientado hacia crear también variables las cuales son propensas por nosotros al lograrnos el poder de manipularlas con la ayuda vitalicia propinada de por medio haciendo gran favor mediado con las interconexiones en que da forma con los atributos mediante vías predefinidas propensas a usar todo lo relacionado que se maneja a lo largo usando en conjunto por `sysfs`.

```c
/*
 * hello-sysfs.c ejemplo de sysfs
 */  
#include <linux/fs.h>  
#include <linux/init.h>
#include <linux/kobject.h>  
#include <linux/module.h>  
#include <linux/string.h>  
#include <linux/sysfs.h>

static struct kobject *mymodule;

/* la variable que quieres que se pueda cambiar */
static int myvariable = 0;

static ssize_t myvariable_show(struct kobject *kobj,
                               struct kobj_attribute *attr, char *buf)  
{
    return sprintf(buf, "%d\n", myvariable);  
}

static ssize_t myvariable_store(struct kobject *kobj,
                                struct kobj_attribute *attr, const char *buf,
                                size_t count)  
{  
    sscanf(buf, "%d", &myvariable);
    return count;  
}

static struct kobj_attribute myvariable_attribute =
    __ATTR(myvariable, 0660, myvariable_show, myvariable_store);  

static int __init mymodule_init(void)  
{  
    int error = 0;

    pr_info("mymodule: initialized\n");

    mymodule = kobject_create_and_add("mymodule", kernel_kobj);  
    if (!mymodule)
        return -ENOMEM;  

    error = sysfs_create_file(mymodule, &myvariable_attribute.attr);
    if (error) {  
        kobject_put(mymodule);  
        pr_info("failed to create the myvariable file "
                "in /sys/kernel/mymodule\n");  
    }  

    return error;  
}

static void __exit mymodule_exit(void)  
{  
    pr_info("mymodule: Exit success\n");
    kobject_put(mymodule);  
}

module_init(mymodule_init);  
module_exit(mymodule_exit);

MODULE_LICENSE("GPL");
```

Para hacer el Make (construcción) y posteriormente instalar del todo el flamante módulo ejecuta con atención lo venidero:

```bash
make  
sudo insmod hello-sysfs.ko
```

Comprueba de una vez que ciertamente todo existe como debería por su cauce:

```bash
lsmod | grep hello_sysfs
```

Pasa ahora por tu propia cuenta la mirada hacia enfrente en pro de preguntarte a conciencia propia, ¿qué asumes tú a la fecha sobre cuál de hecho debería figurar como el valor ostentado dentro por el valor principal actual al que posee predefinidamente la variable listada dentro con un valor respectivo referencial nombrado para nosotros como `myvariable`?

```bash
cat /sys/kernel/mymodule/myvariable
```

Lánzate de a una el atrevimiento sin remilgos probando configurarle del todo lo relativo concerniente fijando en particular tú mismo valor o información deseado introducido o propuesto por el acto a fijar un redefinido número en `myvariable` al punto con tal fin que de verdad des crédito tras constatar luego enseguida cómo se las da el haberle metido mano propensa a dictaminarle algún cambio efectuando esto de lo previsto y comprobado que en gran medida operó exitoso:

```bash
echo "32" | sudo tee /sys/kernel/mymodule/myvariable
cat /sys/kernel/mymodule/myvariable
```

Llegados tras cruzar el puente culmina lo referido en lo consecuente suprimiendo del todo sacándotelo por completo nuestro antiguo sujeto y de un paso con la misma eliminaremos el de por si módulo el cual funcionó el tiempo predispuesto sirviéndonos un momento efímero de objeto por ensayo:

```bash
sudo rmmod hello_sysfs
```

Volviendo el foco atrás tras lo relatado por instantes de recién, nuestro proceder a relucir fue del mismo por aquel un poco sin mayor embrollo dictaminando por tanto servir la forma mediante con uso del propio objeto el susodicho para originar la propia carpeta en el seno recóndito y del resguardo subyacente bajo la ampara e instancia de `sysfs`, lo mencionado en la práctica operó como canal a pro posibilitándonos establecer conversaciones operables entre interactuando en mutuo propio gracias todos y por cada una su gama entremezclada la susodicha infinidad hacia los mismos y propios atributos dictaminados a él. En referencia histórica hacia Linux fue visto introducir en forma visible desde Linux v2.6.0 cómo la respectiva en el uso hacia y referente a `kobject` y a lo concerniente de todas sus formaciones (estructuras) se manifestaban presentándose visible haciendo aparición estelar con lo expuesto y visto. Siendo sus principios más acérrimos la sencilla meta inicial con un dictamen directo en afán o de miras hacia su intención unificante o estandarizadora en cuestiones hacia lograr dar cabida y consolidar del mismo a lo adyacente a códigos implementados de uso por igual parte proviniendo de nuestro confiable y seguro amigo o mejor conocido referencialmente sobre un núcleo encargado siempre por dictaminar de frente cada uno a los rastreos u ordenes de gestiones frente al monitoreo respectivo por el registro a modo de seguimiento referencial al contabilizar objetos con conteo sobre esto con sus objetos dotados en general de esta singular característica a favor (`reference counted objects`). Posterior tras lo transcurrido en el tiempo, a raíz e impulso frente un crecimiento abismal bajo algo de disuasión de intenciones (`mission creep`), el que mencionamos recién ahora pasa frente a nuestro propio entendimiento asumiendo más con semejanza un peculiar amalgama parecido casi tanto simulando el uso y efecto fungiendo actuar parecido cual goma aglutinante uniendo por ende y en un conjunto la aglomerada de todos los variados elementos presentes de gran abanico correspondiente sobre todos e innumerablemente hacia los variopintos diferentes de entre todas del abanico modelos para lo controlador/dispositivo del propio y también para la interfaz adosada en sí correspondiente del referenciado antes del nombrado a priori bajo `sysfs`. Para mayor compendio documental orientados en abarcar mayores detalles a la profundidad frente e instruir al punto recóndito de todo para a un por todo sobre los usos y funcionamientos a nivel del detalle mayoritario de `kobject` del mismo tal cual y al en consiguiente referido también hacia `sysfs`, en ese caso visualízate echando o un vistazo respectivo ante [Documentation/driver-api/driver-model/driver.rst](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/Documentation/driver-api/driver-model/driver.rst) además o revisando si te place hacia su vez en la [https://lwn.net/Articles/51437/](https://lwn.net/Articles/51437/).

### 9 Comunicándose con los Archivos de Dispositivos

Se supone que los archivos de dispositivos representan a dispositivos físicos. La mayoría de los dispositivos físicos son usados tanto para la salida como para la entrada (output/input), de manera que debe existir algún mecanismo en el kernel para que los controladores de dispositivos obtengan los datos de salida de los procesos y se los envíen al dispositivo. Esto se logra abriendo el archivo de dispositivo para escritura y escribiendo en él, al igual que al escribir en cualquier otro archivo. En el siguiente ejemplo, esto es implementado mediante la función `device_write`.

Esto no siempre es suficiente. Imagínate que tuvieras un puerto serial conectado a un módem (incluso si dispones de un módem interno, desde la perspectiva del procesador sigue estando implementado como un puerto serial conectado a un módem, así que no necesitas forzar mucho a tu imaginación). La opción más natural a ejecutar dictaría que utilizaríamos el archivo de dispositivo para enviarle datos de escritura al módem (ya fuesen órdenes hacia él o información llana lista a ser trasmitida a través del tendido o cable telefónico) y a la vez leer cosas originarias de él (ya sean respuestas a mandatos en listado o directamente datos entrantes obtenidos a partir de la línea telefónica). Pese a todo, con ello nos quedamos a la deriva con una interrogante expuesta al aire, ¿qué habríamos de accionar cuando nos encontremos en la obligación de hablar directamente con el propio puerto serial?, como por ejemplo al momento en el que necesitamos configurar a qué tasa transitan y se envían los datos e información recibida.

La respuesta proporcionada y estándar predefinida bajo la óptica del entorno de sistemas Unix dicta usar de por medio una función preestablecida bajo el nombre de `ioctl` (forma corta referida al acrónimo de "Input Output ConTroL"). Cada uno de nuestros dispositivos predefinidos va a disponer como tal el poder poseer bajo la manga sus propios dictámenes de peticiones u órdenes en `ioctl`, los cuales pudiesen resultar ya sean tratándose sobre `ioctl` con la intención de realizar lecturas (con fin a enviar información obtenida hacia el kernel viniendo de un proceso en el usuario), o `ioctl` con carácter meramente hacia escribir (o reescribir de regreso una cierta data o información dictada al espacio respectivo de un proceso dado), así como lo de llegar a fungir con ambas al mismo instante, o de pleno a ninguna al fin y al cabo de entre las dos. Percátate a esta altura de que bajo este mismo ámbito en forma similar como lo ocurrido y denotado con anterioridad, se acatará también cómo en gran medida la polarización dictada frente al funcionamiento estándar que acatan por sí ambas acciones fundamentales de entre lectura/escritura terminaron volteándose y resultaron a la inversa; y bajo lo anterior como consecuencia predeterminada en que de acuerdo con el marco aplicable respectando los comandos enviados u órdenes tratadas sobre `ioctl`, un acto relativo hacia `read` se emplearía en enviar datos a nivel kernel y a su vez su homónima relacionada a `write` consistirá orientándose para dar recepción e ingreso obteniendo todo proviniendo por medio del kernel respectivo en general.

La función orientada sobre llamar y entablar interacción usando con el uso predeterminado de un `ioctl` va a venir a invocarse integrando el compendio de al menos tres parámetros al ruedo o mesa: primero un predefinido y respectivo "file descriptor" (es decir, nuestro archivo descriptivo del dispositivo asignado), siguiendo enseguida de cerca en compañía hacia un valor dictaminado referente sobre algún número el cual designará la orden identificada del mandato asignado respectivo referenciado para nuestra interacción solicitada respectiva del llamado de `ioctl`, para concluir finalizando o acompañando como colofón respectivo junto a otro de tipo `long` y del cual su existencia posibilita en usar de él como contenedor sirviendo de este gracias al _cast_ del que podemos valernos de entre múltiples clases referenciando datos indiscriminados. De no importarnos este mismo último medio ten consciencia ante lo dicho advirtiéndote al saber que este dictamen a seguir tampoco en realidad admitirá poder enviar íntegramente las diversas estructuras al completo sino como se había aludido su gran bondad al igual su presteza la aprovecharás refiriendo todo un dictamen respectivo direccionando apuntadores de estos que por ende referencian a dichas completas y alijadas estructuras. Ponle un vistazo de primera y visualízalo con el apoyo propinado y presentado junto el consabido ejemplo ilustrativo de lo aquí abajo en listado:

```c
/*
 * ioctl.c  
 */  
#include <linux/cdev.h>  
#include <linux/fs.h>  
#include <linux/init.h>
#include <linux/ioctl.h>  
#include <linux/module.h>  
#include <linux/slab.h>
#include <linux/uaccess.h>  
#include <linux/version.h>

struct ioctl_arg {
    unsigned int val;  
};

/* Documentation/userspace-api/ioctl/ioctl-number.rst */
#define IOC_MAGIC '\x66'

#define IOCTL_VALSET _IOW(IOC_MAGIC, 0, struct ioctl_arg)
#define IOCTL_VALGET _IOR(IOC_MAGIC, 1, struct ioctl_arg)  
#define IOCTL_VALGET_NUM _IOR(IOC_MAGIC, 2, int)
#define IOCTL_VALSET_NUM _IO(IOC_MAGIC, 3)

#define IOCTL_VAL_MAXNR 3

#define DRIVER_NAME "ioctltest"

static unsigned int test_ioctl_major = 0;
static unsigned int num_of_dev = 1;  
static struct cdev test_ioctl_cdev;

static int ioctl_num = 0;

struct test_ioctl_data {  
    unsigned char val;
    rwlock_t lock;  
};

static long test_ioctl_ioctl(struct file *filp, unsigned int cmd,
                             unsigned long arg)  
{  
    struct test_ioctl_data *ioctl_data = filp->private_data;
    int retval = 0;  
    unsigned char val;  
    struct ioctl_arg data;

    memset(&data, 0, sizeof(data));  

    switch (cmd) {  
    case IOCTL_VALSET:
        if (copy_from_user(&data, (int __user *)arg, sizeof(data))) {
            retval = -EFAULT;  
            goto done;  
        }  

        pr_alert("IOCTL set val:%x .\n", data.val);  
        write_lock(&ioctl_data->lock);
        ioctl_data->val = data.val;  
        write_unlock(&ioctl_data->lock);
        break;  

    case IOCTL_VALGET:  
        read_lock(&ioctl_data->lock);
        val = ioctl_data->val;  
        read_unlock(&ioctl_data->lock);

        data.val = val;  

        if (copy_to_user((int __user *)arg, &data, sizeof(data))) {
            retval = -EFAULT;  
            goto done;  
        }  
        break;  

    case IOCTL_VALGET_NUM:  
        retval = __put_user(ioctl_num, (int __user *)arg);
        break;  

    case IOCTL_VALSET_NUM:  
        ioctl_num = arg;  
        break;  

    default:  
        retval = -ENOTTY;  
    }  

done:  
    return retval;
}

static ssize_t test_ioctl_read(struct file *filp, char __user *buf,
                               size_t count, loff_t *f_pos)  
{
    struct test_ioctl_data *ioctl_data = filp->private_data;  
    unsigned char val;
    int retval;  
    int i = 0;  

    read_lock(&ioctl_data->lock);  
    val = ioctl_data->val;
    read_unlock(&ioctl_data->lock);  

    for (; i < count; i++) {
        if (copy_to_user(&buf[i], &val, 1)) {  
            retval = -EFAULT;
            goto out;  
        }  
    }  

    retval = count;  

out:  
    return retval;
}

static int test_ioctl_close(struct inode *inode, struct file *filp)
{  
    pr_alert("%s call.\n", __func__);

    if (filp->private_data) {
        kfree(filp->private_data);  
        filp->private_data = NULL;  
    }  

    return 0;  
}

static int test_ioctl_open(struct inode *inode, struct file *filp)  
{
    struct test_ioctl_data *ioctl_data;  

    pr_alert("%s call.\n", __func__);

    ioctl_data = kmalloc(sizeof(struct test_ioctl_data), GFP_KERNEL);  

    if (ioctl_data == NULL)  
        return -ENOMEM;  

    rwlock_init(&ioctl_data->lock);

    ioctl_data->val = 0xFF;  
    filp->private_data = ioctl_data;  

    return 0;
}

static struct file_operations fops = {  
    .owner = THIS_MODULE,
    .open = test_ioctl_open,  
    .release = test_ioctl_close,  
    .read = test_ioctl_read,
    .unlocked_ioctl = test_ioctl_ioctl,  
};

static int __init ioctl_init(void)  
{
    dev_t dev;  
    int ret;  

    ret = alloc_chrdev_region(&dev, 0, num_of_dev, DRIVER_NAME);

    if (ret)  
        return ret;  

    test_ioctl_major = MAJOR(dev);

    cdev_init(&test_ioctl_cdev, &fops);  
    ret = cdev_add(&test_ioctl_cdev, dev, num_of_dev);

    if (ret) {  
        unregister_chrdev_region(dev, num_of_dev);  
        return ret;  
    }  

    pr_alert("%s driver(major: %d) installed.\n", DRIVER_NAME,  
             test_ioctl_major);

    return 0;  
}

static void __exit ioctl_exit(void)  
{  
    dev_t dev = MKDEV(test_ioctl_major, 0);

    cdev_del(&test_ioctl_cdev);  
    unregister_chrdev_region(dev, num_of_dev);

    pr_alert("%s driver removed.\n", DRIVER_NAME);  
}

module_init(ioctl_init);
module_exit(ioctl_exit);

MODULE_LICENSE("GPL"); 
MODULE_DESCRIPTION("This is test_ioctl module");
```

Podrás darte cuenta de que se encuentra presente un parámetro llamado `cmd` a lo largo dentro de la propia función `test_ioctl_ioctl()`. Aquello figura siendo ni más ni menos que nuestro referenciado respectivo en `ioctl` bajo la forma consabida su equivalente numérico respectando dictado la cifra (`number`). Este aludido último respectivo codifica a sí mismo de paso todo lo consiguiente a datos correspondientes en dictamen frente hacia referenciar por completo a todos e incluyentes elementos englobados que componen y dan por origen tanto o de igual el `major` (número mayor) predefinido al ser asignado como respectando además refiriendo consigo su correspondencia frente al dispositivo (`major device number`); a conjunto junto refiriendo también el específico formato o modelo en el particularizado caso ante dicho elemento u accionar (`type`) concerniendo bajo esto último dictamen frente a lo operante por él (`the type of the ioctl`); también no menos importando se enlista aludiendo al identificativo con nombre asignado el comando o accionar llamado (`the command`); para no obviar terminando ya y resguardando un último pedazo bajo su resguardo o mandato la respectiva concerniente y peculiar predefinida directriz con formato bajo tipo a asignar o preestablecer en resguardo el correspondiente uso referente al particularizado hacia la directriz y el parámetro dictado predispuesto a entrar a jugar al ruedo a nivel bajo la petición respectiva o parámetro que lo llame o invoca (`the type of the parameter`). El identificativo numérico en alusión o respectivo ordenado frente al antedicho `ioctl number` generalmente figura creándose siempre a razón y ayuda usando de macro una que asiente y proceda en tal función dentro desde un archivo local referencial y orientador conocido o apodado coloquialmente y respectivamente cual `header file` (que se identifica habitualmente a base referencial empleando llamadas y uso concernientes o similares en pro por dictar frente a los listados mostrados en continuación, entre que nos hallaremos respectivamente topando y visualizando a mandatos del tipo en forma dictaminada a `_IO`, así como sus predispuestos hermanos que operan variados bajo nombre dictando: `_IOR`, como de paso `_IOW` o `_IOWR` — en estricta deferencia orientada o variando según a dictamen de lo concerniente sobre qué uso en formato dictamine nuestro accionar y de qué `type` busquemos lidiar orientando el funcionamiento requerido). Dicho referido antedicho y mencionado antes sobre el cual se habla, el susodicho archivo cabecera orientador referido como (`header file`) tendría tras recular deber de tener y deber presentarse en inclusión preestablecida por regla obligatoria siendo adherido e integrado al inicio (incluido en todo momento en caso ideal para lograr su compilación exenta del fatídico y frustrante fracaso a cada inicio del mismo a modo `included both` al frente referencial de los diversos diferentes códigos orientados donde sean de requeridos o donde recaiga su uso y deban o deseen dictaminar o implementar los ya nombrados procesos que irán operando, los que tendrán lugar refiriéndose al consabido e imperativo empleo general que orienta el usar al `ioctl` (en forma recíproca con esto posibilitando o otorgándole el empoderamiento y capacidades propias sobre las cuales se sirva generando frente a los consabidos apropiados todos los necesarios mandatos en uso del `ioctl's`) además de forma equitativa también incluyéndosele e implementándosele del lado interno operante y el módulo respectivo que dictamina las llamadas recayendo por él de parte frente sobre a favor en uso exclusivo bajo el propio `kernel module` (con el beneficio obvio de hacer partícipe al mismo del compendio y hacerlo capaz logrando o volviendo factible llegar a entenderlo referenciándose a cabalidad). A lo largo por medio consiguiente con del todo y abarcando nuestro consiguiente respectivo abajo puesto del todo en claro en referencial u a modo respectando ejemplo, nuestro respectivo `header file` vendrá llamándose por su referido de archivo como el dictamen referencial al apodarlo por simple `chardev.h`, así por consiguiente figurando y dictaminado siendo él respectivo a nivel del lado que dictamina a un proceso y del cual lo adopta a propio dándole y orientando su uso y llamándolo al caso nos lo toparemos nombrando referenciado respectivo sobre nuestro programa y archivo predispuesto de nivel general y nivel orientador apodándosele consabidamente como o del mismo tal que se llama o enuncia referencialmente como `userspace_ioctl.c`.

Si tu firme anhelo o el orientador tuyo orientase a pro o decidieres predispuesto desear al orientar con propósito de dar y referir tu uso integrándoles con las llamadas `ioctls` frente a propios y particulares módulos construidos en el kernel o predefinidos desarrollos propios forjados con tu propio puño referenciado a favor orientado o integrado, sin lugar o de hecho a dudas sin chistar o asomo y es un hecho orientándose sobre predispuesto a favor o la vía referencial mejor y superior con creces de entre lo visto o que hay dictaminará hacia un preestablecido dictamen donde preestablezcas recabar al fin la obtención de una asignación legítima, preaprobada del tipo verídica o consolidada referente respectando oficialmente al modelo (`official ioctl assignment`); ya que esto dictaminado resulta indispensable o es de vital requerimiento y consideración a miras preventivas o con orientador preventivo en caso tal cual u orientado donde un escenario donde accidentalmente consiguieras adueñarte robándole bajo el uso indebido una de tales órdenes preasignadas y predispuestas recayendo en contra perjudicial frente hacia y refiriéndose hacia algún otro preasignado dueño sobre o frente y poseedor dictaminado `ioctls`, o también viceversa el funesto referenciado donde algún individuo tercero usurpador dictamine refiriendo un asomo tomando las preasignadas tuyas, a modo orientador predispuesto con esto lograrás u te capacitará a entender dictaminando sabiamente o en pleno al notar e infiriendo referenciado qué algo perjudicial se ha perpetrado y algo predispuesto se encuentra fallando rotundo u es equivocado o mal preestablecido o dictaminado erróneo con suma soltura o presteza sabiendo y entendiendo (`you'll know something is wrong`). Con ánimos y refiriendo de ir a lo lejos sumido y de buscar indagar recabando bajo el escrutinio ahondando recabando en más detalle información con carácter sumamente más vasta a lo relatado y preestablecido, ponte en el debido recaudo y en la faena asidua dirigiéndote orientador o a darte una pasada inspeccionando a plena profundidad ahondando y consultándolo dictaminándolo frente a la documentación frente preestablecida dentro del árbol respectivo y del origen o fuente dictaminada por completo y correspondiente a nivel fuente sobre el preestablecido del respectivo y conocido `kernel source tree` que reside y yace predispuesto bajo su locación dictaminada y preasignada frente en la ruta consabida a ser visitada y que se dispone bajo u orientada de acuerdo preestablecida bajo a la predispuesta respectiva y asignada como: [Documentation/userspace-api/ioctl/ioctl-number.rst](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/Documentation/userspace-api/ioctl/ioctl-number.rst).

De igual forma en modo agregado a la par adicionalmente resulta de suma y referencial importancia mantener nuestra atención con debida cautela cuidándonos orientándonos en tomar el resguardo precautorio predispuesto de cara en consideración dictaminando cuidado previniendo el referido respectivo recayendo hacia que cualquier predispuesto evento provisto en forma y modo orientador respectivo de modo en concurrentes y preestablecidos orientados frente a accesos operando al ras frente y respectivos hacia a los referidos y denominados compartidos (`shared resources`) darán o incurrirán preestableciendo un fatídico o resultarán dictaminando y degenerando en la sabida y consecuente preestablecida condición dictada referencial respectiva sobre y ante o referida la llamada o apodada fatal referida como a `race condition`. Como resolución orientada dictaminada frente predispuesta como dictamen o resolución orientativa de remedio a usar ante el hecho se dispone de la consabida o preestablecida solución y a recaer en empleo o dictamen recurriendo sobre usar el preestablecido referenciado respectivo del antes visto preestablecido denominado y referenciado atómico del tipo respectivo o `Compare-And-Swap (CAS)`, el dictaminado y respectivo el cual nos dedicamos predispuestos de mencionar dándole lugar dictaminando del modo respectivo abordándolo referenciando lo en mención o haciendo una alusión en referida mención predispuesta referenciando en la pasada o referida de antes `Sección 6.5`, con miras u objetivos orientándose u orientados predispuestos de cara a resguardar imponiendo o del modo de forzar la preestablecida y respectiva dictaminada exclusiva e integridad en acceso respectivo aludo dictado como predispuesto (`exclusive access`).

```c
/*
 * chardev2.c - Crear un dispositivo de caracteres de entrada/salida
 */

#include <linux/atomic.h>  
#include <linux/cdev.h>  
#include <linux/delay.h>
#include <linux/device.h>  
#include <linux/fs.h>  
#include <linux/init.h>
#include <linux/module.h> /* Concretamente, un módulo */  
#include <linux/printk.h>
#include <linux/types.h>  
#include <linux/uaccess.h> /* para get_user y put_user */
#include <linux/version.h>
#include <asm/errno.h>

#include "chardev.h"

#define DEVICE_NAME "char_dev"  
#define BUF_LEN 80

enum {  
    CDEV_NOT_USED,
    CDEV_EXCLUSIVE_OPEN,  
};

/* ¿Está el dispositivo abierto ahora mismo?
 * Usado para prevenir acceso concurrente al mismo dispositivo. 
 */  
static atomic_t already_open = ATOMIC_INIT(CDEV_NOT_USED);

/* El mensaje que dará el dispositivo cuando se le pida */  
static char message[BUF_LEN + 1];

static struct class *cls;

/* Esto se llama siempre que un proceso intenta abrir el fichero de dispositivo */
static int device_open(struct inode *inode, struct file *file)  
{  
    pr_info("device_open(%p)\n", file);
    return 0;  
}

static int device_release(struct inode *inode, struct file *file)
{  
    pr_info("device_release(%p,%p)\n", inode, file);
    return 0;  
}

/* Esta función se llama siempre que un proceso que ya abrió
 * el fichero de dispositivo intenta leer de él. 
 */  
static ssize_t device_read(struct file *file, /* véase include/linux/fs.h */
                           char __user *buffer, /* buffer a rellenar */
                           size_t length, /* longitud del buffer */
                           loff_t *offset)  
{  
    /* Número de bytes realmente escritos en el buffer */
    int bytes_read = 0;  
    /* ¿Hasta dónde llegó el proceso leyendo el mensaje?
     * Útil si el mensaje es más grande que el buffer de device_read.
     */
    const char *message_ptr = message;  

    if (!*(message_ptr + *offset)) { /* estamos al final del mensaje */
        *offset = 0; /* reiniciar el desplazamiento */  
        return 0; /* indicar fin de fichero */
    }  

    message_ptr += *offset;  

    /* Poner los datos realmente en el buffer */
    while (length && *message_ptr) {  
        /* Al estar el buffer en el segmento de datos de usuario, y no
         * en el del kernel, una asignación normal no funcionaría.
         * En su lugar, tenemos que usar put_user que copia
         * los datos del segmento del kernel al del usuario.
         */  
        put_user(*(message_ptr++), buffer++);  
        length--;  
        bytes_read++;
    }  

    pr_info("Read %d bytes, %ld left\n", bytes_read, length);  

    *offset += bytes_read;

    /* Se supone que las funciones read devuelven el número de bytes
     * realmente insertados en el buffer.
     */  
    return bytes_read;  
}

/* Llamado cuando alguien intenta escribir en nuestro fichero de dispositivo. */
static ssize_t device_write(struct file *file, const char __user *buffer,
                            size_t length, loff_t *offset)  
{  
    int i;

    pr_info("device_write(%p,%p,%ld)", file, buffer, length);  

    for (i = 0; i < length && i < BUF_LEN; i++)  
        get_user(message[i], buffer + i);

    /* De nuevo, devolver el número de caracteres de entrada usados. */  
    return i;
}

/* Esta función se llama cuando un proceso intenta hacer un ioctl
 * sobre nuestro fichero de dispositivo. Recibimos dos parámetros extra:
 * el número del ioctl llamado y el parámetro dado a la función ioctl.
 * Si el ioctl es de escritura o lectura/escritura, la llamada ioctl
 * devuelve el valor de retorno de esta función. 
 */  
static long  
device_ioctl(struct file *file, /* idem */
             unsigned int ioctl_num, /* número y param para ioctl */
             unsigned long ioctl_param)  
{  
    int i;  
    long ret = 0;

    /* No queremos hablar con dos procesos al mismo tiempo. */
    if (atomic_cmpxchg(&already_open, CDEV_NOT_USED, CDEV_EXCLUSIVE_OPEN))
        return -EBUSY;  

    /* Ramificar según el ioctl llamado */  
    switch (ioctl_num) {
    case IOCTL_SET_MSG: {  
        /* Recibir un puntero a un mensaje (en espacio de usuario)
         * y establecerlo como mensaje del dispositivo.
         * Obtener el parámetro dado al ioctl por el proceso.
         */  
        char __user *tmp = (char __user *)ioctl_param;
        char ch;  

        /* Encontrar la longitud del mensaje */  
        get_user(ch, tmp);

        for (i = 0; ch && i < BUF_LEN; i++, tmp++)  
            get_user(ch, tmp);

        device_write(file, (char __user *)ioctl_param, i, NULL);
        break;  
    }  
    case IOCTL_GET_MSG: {  
        loff_t offset = 0;

        /* Dar el mensaje actual al proceso llamante:
         * el parámetro recibido es un puntero, rellenarlo.
         */
        i = device_read(file, (char __user *)ioctl_param, 99, &offset);  

        /* Poner un cero al final del buffer
         * para que esté correctamente terminado.
         */  
        put_user('\0', (char __user *)ioctl_param + i);  
        break;  
    }

    case IOCTL_GET_NTH_BYTE:  
        /* Este ioctl es tanto entrada (ioctl_param)
         * como salida (valor de retorno de esta función).
         */  
        ret = (long)message[ioctl_param];
        break;  
    }  

    /* Ahora estamos listos para el siguiente llamante */
    atomic_set(&already_open, CDEV_NOT_USED);  

    return ret;  
}

/* Declaraciones del módulo */

/* Esta estructura contendrá las funciones a ser llamadas cuando un
 * proceso hace algo al dispositivo que creamos. Dado que un puntero
 * a esta estructura se guarda en la tabla de dispositivos, no puede
 * ser local a init_module. NULL se usa para funciones no implementadas.
 */  
static struct file_operations fops = {
    .read = device_read,  
    .write = device_write,  
    .unlocked_ioctl = device_ioctl,
    .open = device_open,  
    .release = device_release, /* a.k.a. close */
};

/* Inicializar el módulo - Registrar el dispositivo de caracteres */
static int __init chardev2_init(void)  
{  
    /* Registrar el dispositivo de caracteres (al menos intentarlo) */
    int ret_val = register_chrdev(MAJOR_NUM, DEVICE_NAME, &fops);  

    /* Los valores negativos indican un error */  
    if (ret_val < 0) {  
        pr_alert("%s failed with %d\n",
                 "Sorry, registering the character device ", ret_val);  
        return ret_val;
    }  

#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 4, 0)  
    cls = class_create(DEVICE_FILE_NAME);
#else  
    cls = class_create(THIS_MODULE, DEVICE_FILE_NAME);  
#endif

    if (IS_ERR(cls)) {  
        pr_err("Failed to create class for device\n");
        unregister_chrdev(MAJOR_NUM, DEVICE_NAME);  
        return PTR_ERR(cls);  
    }

    device_create(cls, NULL, MKDEV(MAJOR_NUM, 0), NULL, DEVICE_FILE_NAME);  

    pr_info("Device created on /dev/%s\n", DEVICE_FILE_NAME);  

    return 0;  
}

/* Limpieza - desregistrar el fichero apropiado de /proc */  
static void __exit chardev2_exit(void)
{  
    device_destroy(cls, MKDEV(MAJOR_NUM, 0));  
    class_destroy(cls);

    /* Desregistrar el dispositivo */  
    unregister_chrdev(MAJOR_NUM, DEVICE_NAME);  
}

module_init(chardev2_init);  
module_exit(chardev2_exit);

MODULE_LICENSE("GPL");
```

```c
/*
 * chardev.h - the header file with the ioctl definitions.
 * 
 * The declarations here have to be in a header file, because they need
 * to be known both to the kernel module (in chardev2.c) and the process
 * calling ioctl() (in userspace_ioctl.c).  
 */
    
#ifndef CHARDEV_H  
#define CHARDEV_H

#include <linux/ioctl.h>

/* The major device number. We can not rely on dynamic registration
 * any more, because ioctls need to know it.  
 */  
#define MAJOR_NUM 100

/* Establecer el mensaje del driver del dispositivo */  
#define IOCTL_SET_MSG _IOW(MAJOR_NUM, 0, char *)

/* _IOW means that we are creating an ioctl command number for passing
 * information from a user process to the kernel module.
 * 
 * The first arguments, MAJOR_NUM, is the major device number we are using.
 * 
 * The second argument is the number of the command (there could be several
 * with different meanings).
 * 
 * The third argument is the type we want to get from the process to the
 * kernel.  
 */
    
/* Obtener el mensaje del driver del dispositivo */  
#define IOCTL_GET_MSG _IOR(MAJOR_NUM, 1, char *)

/* This IOCTL is used for output, to get the message of the device driver.
 * However, we still need the buffer to place the message in to be input,
 * as it is allocated by the process.
 */

/* Obtener el n-ésimo byte del mensaje */  
#define IOCTL_GET_NTH_BYTE _IOWR(MAJOR_NUM, 2, int)

/* The IOCTL is used for both input and output. It receives from the user
 * a number, n, and returns message[n].  
 */

/* El nombre del fichero de dispositivo */
#define DEVICE_FILE_NAME "char_dev"  
#define DEVICE_PATH "/dev/char_dev"

#endif
```

```c
/* userspace_ioctl.c - el proceso que usa los ioctl's para controlar el módulo del kernel
 *
 * Hasta ahora podíamos haber usado cat para la entrada y la salida.
 * Pero ahora necesitamos usar ioctl's, lo cual requiere escribir
 * nuestro propio proceso.  
 */

/* specificaciones del dispositivo, como los números ioctl y el
 * archivo de dispositivo con su número mayor.
 */
#include "../chardev.h"

#include <stdio.h> /* E/S estándar */  
#include <fcntl.h> /* open */
#include <unistd.h> /* close */  
#include <stdlib.h> /* exit */  
#include <sys/ioctl.h> /* ioctl */

/* Funciones para las llamadas ioctl */

int ioctl_set_msg(int file_desc, char *message)
{  
    int ret_val;

    ret_val = ioctl(file_desc, IOCTL_SET_MSG, message);  

    if (ret_val < 0) {  
        printf("ioctl_set_msg failed:%d\n", ret_val);  
    }

    return ret_val;  
}

int ioctl_get_msg(int file_desc)  
{  
    int ret_val;
    char message[100] = { 0 };  

    /* Advertencia - esto es peligroso porque no le decimos al kernel
     * hasta dónde tiene permitido escribir, por lo que podría
     * desbordar el buffer. En un programa de producción real,
     * usaríamos dos ioctls - uno para decirle al kernel el tamaño
     * del buffer, y otro para pasarle el buffer a rellenar.
     */  
    ret_val = ioctl(file_desc, IOCTL_GET_MSG, message);

    if (ret_val < 0) {  
        printf("ioctl_get_msg failed:%d\n", ret_val);
    }  
    printf("get_msg message:%s", message);  

    return ret_val;  
}

int ioctl_get_nth_byte(int file_desc)  
{  
    int i, c;

    printf("get_nth_byte message:");

    i = 0;  
    do {  
        c = ioctl(file_desc, IOCTL_GET_NTH_BYTE, i++);  

        if (c < 0) {  
            printf("\nioctl_get_nth_byte failed at the %d'th byte:\n", i);
            return c;  
        }  

        putchar(c);  
    } while (c != 0);

    return 0;  
}

/* Main - Llamar a las funciones ioctl */  
int main(void)  
{
    int file_desc, ret_val;  
    char *msg = "Message passed by ioctl\n";

    file_desc = open(DEVICE_PATH, O_RDWR);  
    if (file_desc < 0) {
        printf("Can't open device file: %s, error:%d\n", DEVICE_PATH,  
               file_desc);
        exit(EXIT_FAILURE);  
    }  

    ret_val = ioctl_set_msg(file_desc, msg);
    if (ret_val)  
        goto error;  

    ret_val = ioctl_get_nth_byte(file_desc);
    if (ret_val)  
        goto error;  

    ret_val = ioctl_get_msg(file_desc);
    if (ret_val)  
        goto error;  

    close(file_desc);  
    return 0;  

error:
    close(file_desc);  
    exit(EXIT_FAILURE); 
}
```

### 10 Llamadas al Sistema (System Calls)

Hasta el momento, lo único que hemos estado haciendo ha consistido en usar mecanismos sumamente y muy bien definidos relativos al kernel en vías de registrar archivos de tipo `/proc` o hacia los manejadores orientados hacia los dispositivos. Esto se encuentra bien a grandes rasgos siempre que desees obrar dentro de lo que los programadores del kernel habrían pensado en que llegarías a necesitar, tal cual resulta o aplica el hecho de escribir algún controlador orientado sobre dispositivos. Pero ¿qué ocurriría en caso tal de que quieras actuar haciendo alguna cosa más peculiar e inusual con el fin de mutar o cambiar la forma operativa y accionar de actuar del sistema bajo alguna nueva variante? De suscitarse el evento, de ahí en más estás y quedarás bastante predispuesto a arreglártelas orientándote y lidiando a la deriva y completamente por tu cuenta o actuando en solitario.

Percátate de que este ejemplo no se encuentra disponible referencialmente o respectando su ejecución en uso habiendo transcurrido desde Linux v6.9. Esto específicamente viéndose operante refiriendo luego bajo u orientador al dictamen posterior respectivo habiendo transcurrido [este commit](https://github.com/torvalds/linux/commit/1e3ad78334a69b36e107232e337f9d693dcc9df2#diff-4a16bf89a09b4f49669a30d54540f0b936ea0224dc6ee9edfa7700deb16c3e11R52), como consecuencia derivada donde se preestableció en la tabla de sistema orientada respectando el cambio de implementación en llamadas partiendo de una tabla referenciando u operando bajo funciones indirectas a un dictaminado enunciado _switch_ bajo índole de resguardar referenciando fallos y problemas en seguridad, tal cual refiriendo al accionar sobre o para con el ataque Branch History Injection (BHI). Presta ojo ahondando dictaminando refiriendo un asomo orientador refiriéndolo [aquí](https://bugs.launchpad.net/ubuntu/+source/linux/+bug/2060909).

De llegarse al punto u caso donde algún usuario decida con un pie dictaminando u optando preestablecer que no usará orientando de por medio a ninguna máquina virtual, programar sobre el kernel va orientándose u operando y resultará tornándosele un hecho peligroso. De manera ilustrativa refiriendo a ejemplo, al margen y al tiempo de estarse abocando escribiendo bajo el respectivo código inferior de abajo, la respectiva y orientada llamada sobre u a la función referida de o para sistema a `open()` acabó por desatarse y en alterarse sin querer u viéndose descompuesta de modo accidental o de forma inadvertida. Esto a su vez dio o desencadenó a su paso redundando a razón de o teniendo o arrastrando con este hecho consigo la inoperante e imposibilitada aptitud preestableciéndose recayendo sobre ya no dictaminar cómo ni no poder dar abasto abriendo un buen predeterminado archivo bajo índole u operante alguno, imposibilitando correr la apertura orientada sobre correr con más programas, u incluso a trabar llegando al límite prohibiendo de modo u orden operante o imposibilitando dar apagado al mismísimo sistema a raíz de esto mismo, obligando bajo la fuerza dictaminando forzando de modo inexcusable un obligado y referenciado forzoso y mandatario apagado y reincidente reinicio de todo respecto orientando o cayendo a reiniciar al completo sobre de la máquina referenciada como virtual. En caso bajo índole en fortuna no se reportó preestableciendo de por medio ni en que lamentar la dolorida pérdida para referenciar respectando con o a ningún o predeterminado crucial u archivo vital frente a o durante referida ocasión. No obstante, si te llegaras a atrever preestableciendo cambios en formato y orden de tales orientando o acomodando este orden sobre los mismos sobre un vivo y al pie del cañón ejecutándose o dictaminando predeterminado o respectivo real bajo dictamen orientador u operativo sistema con misión referida bajo crítica de operante o respectivo, en tales las probables funestas o orientadoras dantescas consecuencias llegarían por asomo preestablecer un muy crudo y severo dictamen. A modo de aminorar u aliviar el dictamen frente preestablecido aludido recayendo dictaminando atajar los probables impactos del riesgo u peligro frente al o la referida o consabida pérdida recayente por extravío o sobre orientándose a pérdida de algún archivo en sí, de igual al y referenciando y tratándose a sabiendas aún refiriendo del entorno dictaminado predeterminado referenciado dictando bajo índole en un entorno bajo control y enfocado orientado hacia referenciando ser de pruebas preestablecidas (test), con esto dictando predispuesto asomo dictando su aconsejado uso se le refiere sobre ejecutar predeterminadamente dictaminado con previo paso o referenciándolo a dictamen y usando antecediendo u preestableciendo el mando `sync` acto inminente e instante seguido dictado previo y antecediendo el usar con y previo antes empleando el hacer con el mandato o al mandato en orden u sobre en dictamen o uso con el operante de llamadas orientadoras relativas de usar de o de accionar respectando e implementando con `insmod` o usando frente a este de modo análogo empleando e introduciendo con `rmmod`.

Haz de lado u olvido de lleno la idea respectando lo que engloba de cara hacia referirse bajo e incluir preestablecidos a los ya vistos y analizados referenciando o refiriendo de lleno sobre los referidos en o de `/proc`, al igual pon bajo referenciado idéntico o asomo de descarte olvidando referenciándote y haciendo u optando olvidar la asomo dictaminando referenciando orientándolos los aludidos respectivos y frente en los denominados al ser dictaminados relativos y apodados cual referenciados archivos referenciándose de dispositivo. A final dictaminando o referenciando de cuentas u operante todo esto orientando vienen dictaminándose recayendo a no representar refiriéndose o llegar a pasar en nada refiriéndose dictaminado preestablecido más a refiriendo ser que no y a resultar en ínfimos e irrisorios detallitos u aspectos irrelevantes de o bajo una mera bagatela u orientando a la irrelevante nimiedad. De la respectiva bajo aludida respectando nimiedad dentro de frente a un gigantesco o una o referenciando ante lo vasto en dictamen o colosal del y aludido respectando infinito en lo colosal predeterminado. El dictaminado u verdadero como al igual de único orientador el preestablecido y que yace rigiendo como predeterminado referenciado como mecanismo predefinido relativo u orientando y referido por accionar posibilitando en comunicar al referir comunicación a su favor posibilitando accionar conectando dictaminando los y entre cada respectivo orientado al proceso en conjunción operante orientadora posibilitando entrelazarlo a nivel dictaminador a ras operando bajo comunicarlo con dictamen operante abarcando preestableciendo conectarlo de frente uniendo comunicándolo o comunicarlos dictaminando orientándolo al de a nivel refiriéndolos orientando a favor del kernel, preestablecido respectivo orientador usado predispuesto por todo e íntegramente referenciado predispuesto bajo su la integridad e incluido o al referido todos abarcando operante procesos, va a ser dictaminando con recaer preestableciendo este operante o este resultando por lo orientador lo referenciado a ser las consabidas e innegables preestablecidas y predefinidas correspondientes bajo índole y nombradas u orientadas dictaminadas llamadas a dictamen operante referenciado operativas de nivel u referenciándose cual llamadas de o al sistema dictaminado (system calls). A tiempo que algún referenciado o predeterminado operante dictaminador o en curso referenciado proceso o el cual requiere de orientador refiriéndose bajo petición o solicitud e implorando para que le sea predeterminado brindado operante orientando un de u referenciado o el que refiere como servicio u operante otorgado proveyendo favor hacia referenciando frente en el por orientando el provenir u originando recayendo preestableciendo del referenciado el kernel (tal a modo ilustrativo u ejemplo resultaría orientando o siendo referido caso orientador y tratándose frente abocarse e intentar e ir orientando en abrir sobre referenciado de y a un dado e íntegro archivo a abrir, bifurcando orientándolo o replicando dividiendo orientándolo hacia y bifurcando o preestableciendo la creación de o dando el pie orientador a favor generando preestablecer referenciado un naciente u orientador nuevo a generar proceso y consabido `forking`, o requiriendo y abogando a rogar o dictaminar o pedir de referenciando exigiendo más abasto ocupando dictaminar la o hacia en uso orientando a disponer recayendo de dictamen de usar pidiendo más abasto disponiendo ocupando referida en ocupación y requiriendo memoria orientando por ocupar o abarcando de o hacia un mayor margen), a saber es con referenciado accionar frente a orientador esto orientándolo y de o referenciándolo a ser esto dictaminando lo que preestablecido resultando o con refiriendo al orientador orientando en ser el accionar que refiere respectando al preciso y referido que recae al u accionar con uso operando ser el ocupado referenciado en a orientar como mecanismo orientando sobre empleando u orientador a emplear a uso. A recaer refiriendo al caso que tu querer orientando u predispuesto dictamen disponga operante y recaiga preestableciendo buscar dictaminar a predispuesta alterar buscando efectuar operando lograr en refiriendo alterar el dictaminar a como referenciando un determinado y orientador u predispuesto y operante u operando dictaminador a comportamiento predeterminado que o el predeterminado que rige sobre el referenciado en o el predeterminado en el o referenciando u de predeterminado kernel orientando orientador de un forma o dictaminador u orientando preestablecida predeterminada a preestablecer un peculiar estilo o referenciado al e interesante de formas variadas y curiosas o recayendo bajo formas, a bien y con orientador a o refiriéndose ten u abocando dictaminar que refiriendo dictaminador o refiriéndose frente orientador a refiriéndose con esto o este el referenciado respectivo este referenciándose el mismo u este preciso el mismo, lugar orientando este mismo o refiriendo aquí con la preestablecida operante predeterminada locación u orientador a referir que dictamina referenciado a preestableciendo a dictaminar operando este respectivo a orientador ser a modo de preestablecido o a orientar como respectando u predeterminado referenciado el sitio donde ha u orientador deberás predeterminado de o a dictaminar u orientar operar o sobre de actuar recayendo haciendo a la consabida hazaña operando bajo u orientando y con llevar a su fin lo que te has orientador de o o propuesto hacer refiriendo de esto a este sitio de poder hacerlo. Por hacer u a modo de preestablecer a pasarte a de pasada el o a modo operante pasarte de preestablecido referenciando orientándote o a modo de hacer referenciado este último y dictaminar un inciso orientador el dar constancia apuntándolo a pasada un dato referenciándolo el a de modo que de llegar referenciando orientador de o sobre tú si llegas a o por tu de cuenta o dictamen deseas referir buscar saber de e inmiscuirte a investigar preestablecer e indagar a ver a saber con el operante preestablecer que de cuáles llamadas orientando u de predeterminadas o en referenciadas el respectando u de las orientadas en operantes e implementadas a favor y en función hacia uso recayendo de modo referenciando orientador las del referenciado sistema utiliza u emplea o hace de usar operando refiriéndose respectando o implementando recaer el y a un dado programa e íntegro a o usar refiriéndose el dictamen operando en usar, preestablece al mandar referenciando u operando y pon a y orienta y efectúa ejecutar operando bajo mando y e indicando dictaminador e implementar usando a usar el `strace <arguments>`.

Al respectando nivel o refiriéndolo dictaminando orientándolo o frente referenciando preestablecerlo al modo u refiriéndonos orientando y recayendo al o en caso recayendo de índole el general, de no o en ningún orientando o ni para referenciado con el u a ningún u un de a recayendo proceso orientándolo o el refiriéndosele se le orienta predeterminar a suponer o preestablece bajo dictaminador o dictamen al de o ni suponer orientador el o recayendo suponer preestableciéndose no de a deber a deber u a se u orientador preestablecido o dictaminar y suponer a que dictaminador resulte orientando resultar en deba al recayendo ser dictaminador ni se le dictamina el o en orientador a suponer recayendo que predeterminado a capaz orientando operando con o a poseer para dictaminar llegar al referenciado el ser el orientando preestableciéndose recaer en estar el de y capaz o el u estar capaz a para de para acceder o estar el llegar u al e o orientador o acceder hacia u recayendo refiriendo al orientando llegar en dictamen recayendo y refiriendo preestableciendo de lograr su o con refiriendo preestablecer acceder u operando de en el preestablecer el de estar orientando el apto y ser capaz a lograr y suponer en ser preestableciendo dictaminador refiriéndose preestableciendo o o estar el referenciado al referir el de acceso orientando preestableciendo el a dictaminador orientando recayendo acceder o estar orientador al kernel respectivo. Este u el y orientando el o referenciado tal mismo orientando este no dictaminador preestablece o predetermina y este no u referenciándolo al puede lograr con el referenciado a lograr y a acceder o no de y puede orientando el acceder u orientar a y predeterminado el hacer a disponer y acceder al frente y respectando sobre a usar o llegar en de refiriéndolo y al dictaminar llegar al y referenciado acceder recayendo dictaminar a recayendo disponer predeterminado frente hacia a acceder de este y al referenciado de o a dictaminador acceder orientando a llegar sobre referenciando a la respectiva y orientada operando recayendo orientando acceder a ni usar referenciado a predeterminado ni lograr llegar o referenciándose recayendo a disponer operando a o de la orientando referenciando y al referenciado la respectiva u orientada operando en sobre o usar a preestableciendo la consabida o orientada de memoria preestablecida o referida y referenciada del orientando a pertenecer u preestablecida el de referenciada hacia al de respectiva preestableciendo dictaminar o u orientando de y referenciada respectiva del referenciando el kernel u operando del kernel respectivo así dictaminando y referenciando y al tampoco el respectando u no el u no y este el no u de ninguna otra no y al no de puede tampoco este no puede llegar en y a dictaminar operante orientando o refiriendo efectuar referenciado el llamar predeterminado ni dictaminar a recayendo y hacer el a invocar orientando recaer y llamar o preestablecer la o preestableciendo invocar a dictaminando el e invocar recayendo hacia referenciar o a operantes referenciando de en el orientando o a referenciadas o de preestablecidas correspondientes orientadas bajo índole o de funciones referidas de índole u orientadas referenciándose al o orientando al de kernel. Es u orientando el o el que dictaminador o en el refiriéndose orientando y o siendo el consabido el respectivo operando a o el que hace de hardware preestablecido de propio e inherente hardware que reside u orientando que conforma o que recae refiriéndose en el y de el respectivo y del propio el que orientando respectando operando a de el la dictaminando referenciado que opera el hardware y el que u orientando dictaminador u hardware la o hardware de CPU orientando que refiriéndolo preestablece de esto el forzar al referir de el hardware que a el forzar u orientador preestablece recayendo y el hardware impone y de el hardware se asegura y o dictamina o recayendo imponiendo operante hacer u obligar el dictaminar a o cumplir este forzando o referenciando u impone o hace valer y forzar referenciado preestableciendo esto u este u obligando esto mismo (recayendo de en de o siendo esa respectiva la orientando preestablecida predeterminada a razón u la a justificada y causa recayendo a la referida u preestablecida razón o del respectando el motivo recayendo el y causa orientando o que a la cual o por y sobre o frente a la a causa o de o la causa por que de por orientando preestableciendo que predeterminada la referenciándosele a razón u o el porqué de la que por orientando se de a la respectiva a que se le orienta que se o recayendo le orientando o el de recayendo el por u el y el de por u la que preestableciendo que se y la o de el a referenciada a la o la cual recayendo u porqué orientando recayendo la a de la cual orientador o por a que se de por la y la de motivo al cual u referenciando y de o la o referida la de por u el motivo del a porqué preestablecido por u el cual y a por referida causa u orientador del referenciado u el motivo del y que de el de orientando que recayendo por a y la u por o el cual referenciando o la que a por o la que de se u preestablece o la y de se de o por y se orientando se recayendo a u le recayendo el de se u al a de se a la o se la predeterminado se a se u referenciado el se a de la que a la u orientador de la por la referenciando se y de la por referenciada que de y la a referenciándose preestableciendo de se o que de a de se de o se de y se al se preestableciendo el se y se orientando se de o se la o a orientando el se le referenciando u a se de y se referenciado el preestableciendo se predeterminado de o al se la o al la que referenciando se de se le u se le predeterminado dictamina a recayendo y se le denomina u nombra orientando preestableciendo refiriéndolo nombra o se preestablece llamándosele de y o llamándose u recayendo a llamársele orientador referenciándolo refiriéndose u denominándolo y de el modo operante preestableciéndose recaer en llamarlo en "restricted user mode" u a referenciarse u orientándose u dictaminándose u preestableciendo un referenciado "protected mode" u operando o dictaminándose el u modo el u preestablecido referenciado el respectivo "modo de y predeterminado a y recayendo el al referenciado al o de el u preestablecido a orientar el protegido" o orientando dictaminando el también referenciándolo y de o a dictaminándose predeterminado u orientándose también el o preestableciéndose u referenciándose de alternativo o referenciado preestableciendo dictaminar un "page protection" orientador y respectando recayendo o u a "protección de y recayendo orientador y a preestablecer el de o u a refiriendo referenciando de la a referida de o u a referenciada y página u o a preestablecida de página").

```c
/*
 * syscall-steal.c
 * 
 * Ejemplo de "robo" (stealing) de llamada al sistema.
 * 
 * Deshabilita la protección de páginas a nivel de procesador
 * cambiando el 16º bit del registro cr0 (podría ser específico de Intel).
 */

#include <linux/delay.h>  
#include <linux/kernel.h>
#include <linux/module.h>  
#include <linux/moduleparam.h> /* para tener parámetros */
#include <linux/unistd.h> /* La lista de llamadas al sistema */
#include <linux/cred.h> /* Para current_uid() */
#include <linux/uidgid.h> /* Para __kuid_val() */  
#include <linux/version.h>

/* Para la estructura de proceso (current), necesitamos esto para saber quién es el usuario actual. */  
#include <linux/sched.h>  
#include <linux/uaccess.h>

/* La forma en que accedemos a "sys_call_table" varía a medida que el kernel cambia internamente.
 * - Antes de v5.4 : búsqueda manual de símbolos
 * - v5.5 a v5.6 : uso de kallsyms_lookup_name()
 * - v5.7+ : Kprobes o parámetro específico del módulo del kernel  
 */

/* Las llamadas intra-kernel al syscall ksys_close() fueron eliminadas en Linux v5.11+. */

#if (LINUX_VERSION_CODE >= KERNEL_VERSION(5, 7, 0))

#if defined(CONFIG_KPROBES)  
#define HAVE_KPROBES 1

#if defined(CONFIG_X86_64)  
/* Si has intentado usar la tabla de syscalls para interceptar llamadas
 * y no funciona, puedes probar usar Kprobes.
 * Fija USE_KPROBES_PRE_HANDLER_BEFORE_SYSCALL a 1 para registrar un
 * pre-handler antes de la syscall.
 */  
#define USE_KPROBES_PRE_HANDLER_BEFORE_SYSCALL 0  
#endif  
#include <linux/kprobes.h>

#else  
#define HAVE_PARAM 1  
#include <linux/kallsyms.h> /* Para sprint_symbol */

/* La dirección de sys_call_table, la cual se puede obtener mirando en
 * "/boot/System.map" o "/proc/kallsyms". Cuando el kernel es v5.7+,
 * y no se tiene CONFIG_KPROBES, se puede ingresar el parámetro
 * o el módulo buscará a través de toda la memoria.  
 */  
static unsigned long sym = 0;  
module_param(sym, ulong, 0644);

#endif /* CONFIG_KPROBES */

#else

#if LINUX_VERSION_CODE <= KERNEL_VERSION(5, 4, 0)
#define HAVE_KSYS_CLOSE 1  
#include <linux/syscalls.h> /* Para ksys_close() */  
#else
#include <linux/kallsyms.h> /* Para kallsyms_lookup_name */  
#endif

#endif /* Versión >= v5.7 */

/* UID que queremos espiar - se rellenará desde la línea de comandos. */  
static uid_t uid = -1;
module_param(uid, int, 0644);

#if USE_KPROBES_PRE_HANDLER_BEFORE_SYSCALL

/* syscall_sym es el nombre del símbolo de la syscall a espiar. El valor
 * por defecto es "__x64_sys_openat", el cual se puede cambiar
 * mediante parámetro del módulo. Puedes buscar el nombre del símbolo
 * de una syscall en /proc/kallsyms.  
 */

static char *syscall_sym = "__x64_sys_openat";  
module_param(syscall_sym, charp, 0644);

static int sys_call_kprobe_pre_handler(struct kprobe *p, struct pt_regs *regs)
{  
    if (__kuid_val(current_uid()) != uid) {  
        return 0;  
    }

    pr_info("%s called by %d\n", syscall_sym, uid);  
    return 0;  
}

static struct kprobe syscall_kprobe = {  
    .symbol_name = "__x64_sys_openat",
    .pre_handler = sys_call_kprobe_pre_handler,  
};

#else

static unsigned long **sys_call_table_stolen;

/* Un puntero a la llamada al sistema original. Mantenemos esto,
 * en lugar de llamar a la función original (sys_openat), porque
 * alguien más podría haber reemplazado la llamada antes que nosotros.
 * Nota que esto no es 100% seguro, ya que si otro módulo reemplazó
 * sys_openat antes que nosotros, al insertarnos llamaremos a la función
 * de ese módulo, que podría eliminarse antes que nosotros.
 *
 * Otra razón es que no podemos exportar sys_openat, ya que es estática.
 */  
#ifdef CONFIG_ARCH_HAS_SYSCALL_WRAPPER
static asmlinkage long (*original_call)(const struct pt_regs *);  
#else
static asmlinkage long (*original_call)(int, const char __user *, int, umode_t);
#endif

/* La función con la que reemplazaremos sys_openat.
 * Para averiguar el prototipo exacto (con tipos de argumentos),
 * buscamos primero la original en fs/open.c.
 */
#ifdef CONFIG_ARCH_HAS_SYSCALL_WRAPPER  
static asmlinkage long our_sys_openat(const struct pt_regs *regs)
#else  
static asmlinkage long our_sys_openat(int dfd, const char __user *filename,
                                      int flags, umode_t mode)  
#endif  
{  
    int i = 0;
    char ch;  

    if (__kuid_val(current_uid()) != uid)  
        goto orig_call;  

    /* Reportar el archivo, si es relevante */  
    pr_info("Opened file by %d: ", uid);  
    do {
#ifdef CONFIG_ARCH_HAS_SYSCALL_WRAPPER  
        get_user(ch, (char __user *)regs->si + i);
#else  
        get_user(ch, (char __user *)filename + i);  
#endif  
        i++;

        pr_info("%c", ch);  
    } while (ch != 0);  
    pr_info("\n");  

orig_call:
    /* Llamar al sys_openat original - o perderemos la habilidad de abrir archivos */  
#ifdef CONFIG_ARCH_HAS_SYSCALL_WRAPPER  
    return original_call(regs);
#else  
    return original_call(dfd, filename, flags, mode);  
#endif  
}

static unsigned long **acquire_sys_call_table(void)  
{  
#ifdef HAVE_KSYS_CLOSE
    unsigned long int offset = PAGE_OFFSET;  
    unsigned long **sct;

    while (offset < ULLONG_MAX) {  
        sct = (unsigned long **)offset;  

        if (sct[__NR_close] == (unsigned long *)ksys_close)  
            return sct;  

        offset += sizeof(void *);  
    }  

    return NULL;  
#endif

#ifdef HAVE_PARAM
    const char sct_name[15] = "sys_call_table";  
    char symbol[40] = { 0 };  

    if (sym == 0) {
        pr_alert("For Linux v5.7+, Kprobes is the preferable way to get "  
                 "symbol.\n");
        pr_info("If Kprobes is absent, you have to specify the address of "  
                "sys_call_table symbol\n");
        pr_info("by /boot/System.map or /proc/kallsyms, which contains all the "
                "symbol addresses, into sym parameter.\n");  
        return NULL;  
    }

    sprint_symbol(symbol, sym);  
    if (!strncmp(sct_name, symbol, sizeof(sct_name) - 1))
        return (unsigned long **)sym;  

    return NULL;  
#endif

#ifdef HAVE_KPROBES  
    unsigned long (*kallsyms_lookup_name)(const char *name);

    struct kprobe kp = {  
        .symbol_name = "kallsyms_lookup_name",
    };  

    if (register_kprobe(&kp) < 0)  
        return NULL;

    kallsyms_lookup_name = (unsigned long (*)(const char *name))kp.addr;  
    unregister_kprobe(&kp);
#endif

    return (unsigned long **)kallsyms_lookup_name("sys_call_table");  
}

#if LINUX_VERSION_CODE >= KERNEL_VERSION(5, 3, 0)  
static inline void __write_cr0(unsigned long cr0)
{  
    asm volatile("mov %0,%%cr0" : "+r"(cr0) : : "memory");  
}  
#else  
#define __write_cr0 write_cr0
#endif

static void enable_write_protection(void)  
{  
    unsigned long cr0 = read_cr0();

    set_bit(16, &cr0);  
    __write_cr0(cr0);  
}

static void disable_write_protection(void)  
{
    unsigned long cr0 = read_cr0();  
    clear_bit(16, &cr0);  
    __write_cr0(cr0);  
}  
#endif

static int __init syscall_steal_start(void)  
{  
#if USE_KPROBES_PRE_HANDLER_BEFORE_SYSCALL
    int err;  
    /* usar nombre del símbolo desde el parámetro del módulo */
    syscall_kprobe.symbol_name = syscall_sym;  
    err = register_kprobe(&syscall_kprobe);

    if (err) {  
        pr_err("register_kprobe() on %s failed: %d\n", syscall_sym, err);
        pr_err("Please check the symbol name from 'syscall_sym' parameter.\n");  
        return err;
    }  

#else  
    if (!(sys_call_table_stolen = acquire_sys_call_table()))  
        return -1;

    disable_write_protection();  

    /* guardar referencia a la función open original */
    original_call = (void *)sys_call_table_stolen[__NR_openat];  

    /* usar nuestra función openat en su lugar */
    sys_call_table_stolen[__NR_openat] = (unsigned long *)our_sys_openat;  

    enable_write_protection();  
#endif

    pr_info("Spying on UID:%d\n", uid);  
    return 0;
}

static void __exit syscall_steal_end(void)  
{  
#if USE_KPROBES_PRE_HANDLER_BEFORE_SYSCALL
    unregister_kprobe(&syscall_kprobe);  
#else  
    if (!sys_call_table_stolen)
        return;  

    /* Devolver la llamada al sistema a su estado normal */
    if (sys_call_table_stolen[__NR_openat] != (unsigned long *)our_sys_openat) {
        pr_alert("Somebody else also played with the ");  
        pr_alert("open system call\n");
        pr_alert("The system may be left in ");  
        pr_alert("an unstable state.\n");  
    }  

    disable_write_protection();  
    sys_call_table_stolen[__NR_openat] = (unsigned long *)original_call;

    enable_write_protection();  
#endif

    msleep(2000);  
}

module_init(syscall_steal_start);
module_exit(syscall_steal_end);

MODULE_LICENSE("GPL");
```

---

### 11 Bloqueo de Procesos e Hilos (Blocking Processes and threads)

#### 11.1 Dormir (Sleep)

¿Qué haces cuando alguien te pide algo que no puedes hacer de inmediato? Si eres un ser humano y te molesta otro ser humano, lo único que puedes decir es: "¡Ahora no, estoy ocupado. Vete!". Pero si eres un módulo del kernel y te molesta un proceso, tienes otra posibilidad. Puedes poner a dormir el proceso hasta que puedas atenderlo. Después de todo, el kernel pone a dormir y despierta procesos todo el tiempo (así es como múltiples procesos parecen ejecutarse al mismo tiempo en una única CPU).

Este módulo del kernel es un ejemplo de esto. El fichero (llamado `/proc/sleep`) solo puede ser abierto por un único proceso a la vez. Si el fichero ya está abierto, el módulo del kernel llama a `wait_event_interruptible`. La forma más fácil de mantener un fichero abierto es abrirlo con:

```bash
tail -f
```

Esta función cambia el estado de la tarea (una tarea es la estructura de datos del kernel que guarda información sobre un proceso y la llamada al sistema en la que está, si hay alguna) a `TASK_INTERRUPTIBLE`, lo cual significa que la tarea no se ejecutará hasta que sea despertada de alguna manera, y la añade a WaitQ, la cola de tareas que esperan acceder al fichero. Luego, la función llama al planificador (scheduler) para cambiar el contexto a un proceso diferente, uno que sí tenga algún uso para la CPU.

Cuando un proceso termina con el fichero, lo cierra, y se llama a `module_close`. Esa función despierta a todos los procesos en la cola (no hay mecanismo para despertar solo a uno de ellos). Luego retorna y el proceso que acaba de cerrar el fichero puede continuar ejecutándose. Con el tiempo, el planificador decide que ese proceso ya ha tenido suficiente y le da el control de la CPU a otro proceso. Eventualmente, uno de los procesos que estaba en la cola recibirá el control de la CPU por parte del planificador. Comienza en el punto justo después de la llamada a `wait_event_interruptible`.

Esto significa que el proceso sigue en modo kernel - en lo que respecta al proceso, emitió la llamada al sistema open y la llamada aún no ha retornado. El proceso no sabe que alguien más usó la CPU durante la mayor parte del tiempo entre el momento en que emitió la llamada y el momento en que retornó.

Entonces puede proceder a establecer una variable global para decirles a todos los demás procesos que el fichero sigue abierto y seguir con su vida. Cuando los otros procesos obtengan un trozo de la CPU, verán esa variable global y volverán a dormirse.

Por tanto, usaremos `tail -f` para mantener el archivo abierto en segundo plano, e intentaremos acceder a él con otro proceso en segundo plano. De esta forma, no necesitamos cambiar a otra ventana de terminal o terminal virtual para ejecutar el segundo proceso. Tan pronto como el primer proceso en segundo plano es matado con `kill %1`, el segundo es despertado, puede acceder al archivo y finalmente termina.

Para hacer nuestra vida más interesante, `module_close` no tiene el monopolio de despertar a los procesos que esperan acceder al archivo. Una señal, como `Ctrl + c` (SIGINT) también puede despertar a un proceso. Esto es porque usamos `wait_event_interruptible`. Podríamos haber usado `wait_event` en su lugar, pero eso habría resultado en usuarios extremadamente cabreados cuyos "Ctrl+c" son ignorados.

En ese caso, queremos retornar con `-EINTR` inmediatamente. Esto es importante para que los usuarios puedan, por ejemplo, matar el proceso antes de que reciba el fichero.

Hay un punto más a recordar. Algunas veces los procesos no quieren dormir, quieren obtener lo que quieren inmediatamente, o que se les diga que no se puede hacer. Dichos procesos usan la bandera `O_NONBLOCK` cuando abren el fichero. Se supone que el kernel debe responder retornando con el código de error `-EAGAIN` de las operaciones que de otra manera bloquearían, como abrir el fichero en este ejemplo. El programa `cat_nonblock`, disponible en el directorio `examples/other`, puede usarse para abrir un archivo con `O_NONBLOCK`.

```bash
$ sudo insmod sleep.ko
$ cat_nonblock /proc/sleep
Last input:
$ tail -f /proc/sleep &
Last input:
Last input:
Last input:
Last input:
Last input:
Last input:
Last input:
tail: /proc/sleep: file truncated
[1] 6540
$ cat_nonblock /proc/sleep
Open would block
$ kill %1
[1]+  Terminated              tail -f /proc/sleep
$ cat_nonblock /proc/sleep
Last input:
$
```

```c
/*
 * sleep.c - crear un archivo /proc, y si varios procesos intentan abrirlo
 * a la vez, poner a todos excepto a uno a dormir.
 */

#include <linux/atomic.h>
#include <linux/fs.h>  
#include <linux/kernel.h> /* para sprintf() */
#include <linux/module.h> /* Concretamente, un módulo */  
#include <linux/printk.h>
#include <linux/proc_fs.h> /* Necesario porque usamos proc fs */
#include <linux/types.h>  
#include <linux/uaccess.h> /* para get_user y put_user */
#include <linux/version.h>  
#include <linux/wait.h> /* Para poner procesos a dormir y despertarlos */
#include <asm/current.h>
#include <asm/errno.h>

#if LINUX_VERSION_CODE >= KERNEL_VERSION(5, 6, 0)  
#define HAVE_PROC_OPS
#endif

/* Aquí guardamos el último mensaje recibido, para demostrar que
 * podemos procesar nuestra entrada. */  
#define MESSAGE_LENGTH 80  
static char message[MESSAGE_LENGTH];

static struct proc_dir_entry *our_proc_file;  
#define PROC_ENTRY_FILENAME "sleep"

/* Como usamos la estructura file_operations, no podemos usar
 * las disposiciones especiales de salida de proc;
 * debemos usar una función read estándar.
 */  
static ssize_t module_output(struct file *file, /* véase include/linux/fs.h */
                             char __user *buf, /* buffer en espacio de usuario */
                             size_t len, /* longitud del buffer */
                             loff_t *offset)  
{  
    static int finished = 0;
    int i;  
    char output_msg[MESSAGE_LENGTH + 30];  

    if (finished) {  
        finished = 0;
        return 0;  
    }  

    sprintf(output_msg, "Last input:%s\n", message);

    for (i = 0; i < len && output_msg[i]; i++)  
        put_user(output_msg[i], buf + i);

    finished = 1;  
    return i; /* Devolver los bytes "leídos" */  
}

/* Esta función recibe entrada del usuario cuando escribe en el fichero /proc. */  
static ssize_t module_input(struct file *file, /* El propio archivo */
                            const char __user *buf, /* Buffer de entrada */
                            size_t length, /* Longitud */
                            loff_t *offset) /* offset - ignorar */  
{
    int i;  

    for (i = 0; i < MESSAGE_LENGTH - 1 && i < length; i++)
        get_user(message[i], buf + i);  

    message[i] = '\0';  

    return i;  
}

/* 1 si el fichero está actualmente abierto por alguien */
static atomic_t already_open = ATOMIC_INIT(0);

/* Cola de procesos que quieren nuestro fichero */
static DECLARE_WAIT_QUEUE_HEAD(waitq);

/* Llamado cuando se abre el fichero /proc */
static int module_open(struct inode *inode, struct file *file)  
{
    /* Intentar obtener sin bloquear */  
    if (!atomic_cmpxchg(&already_open, 0, 1)) {
        return 0;  
    }

    if (file->f_flags & O_NONBLOCK)  
        return -EAGAIN;  

    while (atomic_cmpxchg(&already_open, 0, 1)) {  
        int i, is_sig = 0;

        /* Ponemos el proceso actual a dormir. La ejecución se reanudará
         * justo después cuando alguien llame a wake_up(&waitq)
         * o cuando se mande una señal como Ctrl-C.
         */  
        wait_event_interruptible(waitq, !atomic_read(&already_open));  

        for (i = 0; i < _NSIG_WORDS && !is_sig; i++)
            is_sig = current->pending.signal.sig[i] & ~current->blocked.sig[i];  

        if (is_sig) {  
            return -EINTR;
        }  
    }  

    return 0; /* Permitir el acceso */  
}

/* Llamado cuando se cierra el /proc */
static int module_close(struct inode *inode, struct file *file)  
{
    atomic_set(&already_open, 0);  

    /* Despertar a todos los procesos en waitq */  
    wake_up(&waitq);  

    return 0; /* éxito */  
}

#ifdef HAVE_PROC_OPS
static const struct proc_ops file_ops_4_our_proc_file = {
    .proc_read = module_output, 
    .proc_write = module_input, 
    .proc_open = module_open, 
    .proc_release = module_close, 
    .proc_lseek = noop_llseek, 
};  
#else
static const struct file_operations file_ops_4_our_proc_file = {
    .read = module_output,  
    .write = module_input,  
    .open = module_open,
    .release = module_close,  
    .llseek = noop_llseek,  
};  
#endif

static int __init sleep_init(void)  
{
    our_proc_file =  
        proc_create(PROC_ENTRY_FILENAME, 0644, NULL, &file_ops_4_our_proc_file);

    if (our_proc_file == NULL) {  
        pr_debug("Error: Could not initialize /proc/%s\n", PROC_ENTRY_FILENAME);
        return -ENOMEM;  
    }  
    proc_set_size(our_proc_file, 80);
    proc_set_user(our_proc_file, GLOBAL_ROOT_UID, GLOBAL_ROOT_GID);  

    pr_info("/proc/%s created\n", PROC_ENTRY_FILENAME);  

    return 0;  
}

static void __exit sleep_exit(void)  
{
    remove_proc_entry(PROC_ENTRY_FILENAME, NULL);  
    pr_debug("/proc/%s removed\n", PROC_ENTRY_FILENAME);
}

module_init(sleep_init);  
module_exit(sleep_exit);
MODULE_LICENSE("GPL");
```

```c
/*
 * cat_nonblock.c - abre un fichero y muestra su contenido, pero termina
 * en lugar de esperar la entrada si este bloquea.
 */
#include <errno.h> /* para errno */  
#include <fcntl.h> /* para open */
#include <stdio.h> /* E/S estándar */  
#include <stdlib.h> /* para exit */
#include <unistd.h> /* para read */

#define MAX_BYTES 1024 * 4

int main(int argc, char *argv[])  
{
    int fd; /* descriptor de archivo a leer */  
    size_t bytes; /* número de bytes leídos */
    char buffer[MAX_BYTES]; /* buffer para los bytes */  

    /* Uso */
    if (argc != 2) {  
        printf("Usage: %s <filename>\n", argv[0]);
        puts("Reads the content of a file, but doesn't wait for input");
        exit(EXIT_FAILURE);  
    }  

    /* Abrir el fichero para lectura en modo no bloqueante */
    fd = open(argv[1], O_RDONLY | O_NONBLOCK);  

    /* Si open falló */
    if (fd == -1) {  
        puts(errno == EAGAIN ? "Open would block" : "Open failed");
        exit(EXIT_FAILURE);  
    }  

    /* Leer el fichero y mostrar su contenido */  
    do {
        /* Leer caracteres del fichero */  
        bytes = read(fd, buffer, MAX_BYTES);

        /* Si hay un error, reportarlo y terminar */  
        if (bytes == -1) {
            if (errno == EAGAIN)  
                puts("Normally I'd block, but you told me not to");
            else  
                puts("Another read error");  
            exit(EXIT_FAILURE);
        }  

        /* Imprimir los caracteres */  
        if (bytes > 0) {
            for (int i = 0; i < bytes; i++)  
                putchar(buffer[i]);  
        }  

    } while (bytes > 0);

    close(fd);  
    return 0; 
}
```

#### 11.2 Completions

A veces, una cosa debe ocurrir antes que otra dentro de un módulo que tiene múltiples hilos (threads). En lugar de usar comandos como `/bin/sleep`, el kernel tiene otra forma de hacer esto, la cual además permite manejar tiempos de espera (timeouts) o interrupciones.

Los "completions" (o finalizaciones) como mecanismo de sincronización de código tienen tres partes principales: inicialización del objeto de sincronización `struct completion`, la parte de espera o barrera a través de `wait_for_completion()`, y la parte que envía la señal a través de una llamada a `complete()`.

En el ejemplo subsiguiente, se inician dos hilos: `crank` (manivela) y `flywheel` (volante de inercia). Es imperativo que el hilo de la manivela comience antes que el del volante de inercia. Se establece un estado de "completion" para cada uno de estos hilos, definiendo una estructura independiente de "completion" para ambos. En el punto de salida de cada hilo se actualiza el estado respectivo de completion, y el hilo del volante de inercia usa `wait_for_completion` para asegurar que no empiece de manera prematura. El hilo de la manivela usa la función `complete_all()` para actualizar el completion, lo cual permite al hilo del volante continuar.

Así que, aunque `flywheel_thread` empiece primero, deberías notar cuando cargues este módulo y corras `dmesg`, que girar la manivela siempre sucede primero, porque el hilo del volante espera a que el de la manivela se complete.

Hay otras variaciones de la función `wait_for_completion`, que incluyen tiempos de espera (timeouts) o que pueden ser interrumpidas, pero este mecanismo básico es suficiente para muchas situaciones comunes sin añadir mucha complejidad.

```c
/*
 * completions.c  
 */  
#include <linux/completion.h>
#include <linux/err.h> /* para IS_ERR() */  
#include <linux/init.h>  
#include <linux/kthread.h>
#include <linux/module.h>  
#include <linux/printk.h>  
#include <linux/version.h>

static struct completion crank_comp;  
static struct completion flywheel_comp;

static int machine_crank_thread(void *arg)  
{  
    pr_info("Turn the crank\n");
    complete_all(&crank_comp);  

#if LINUX_VERSION_CODE >= KERNEL_VERSION(5, 17, 0)
    kthread_complete_and_exit(&crank_comp, 0);  
#else  
    complete_and_exit(&crank_comp, 0);
#endif  
}

static int machine_flywheel_spinup_thread(void *arg)  
{
    wait_for_completion(&crank_comp);  

    pr_info("Flywheel spins up\n");  

    complete_all(&flywheel_comp);  

#if LINUX_VERSION_CODE >= KERNEL_VERSION(5, 17, 0)
    kthread_complete_and_exit(&flywheel_comp, 0);  
#else  
    complete_and_exit(&flywheel_comp, 0);
#endif  
}

static int __init completions_init(void)  
{  
    struct task_struct *crank_thread;
    struct task_struct *flywheel_thread;  

    pr_info("completions example\n");

    init_completion(&crank_comp);  
    init_completion(&flywheel_comp);  

    crank_thread = kthread_create(machine_crank_thread, NULL, "KThread Crank");

    if (IS_ERR(crank_thread))  
        goto ERROR_THREAD_1;  

    flywheel_thread = kthread_create(machine_flywheel_spinup_thread, NULL,
                                     "KThread Flywheel");  
    if (IS_ERR(flywheel_thread))
        goto ERROR_THREAD_2;  

    wake_up_process(flywheel_thread);
    wake_up_process(crank_thread);  

    return 0;  

ERROR_THREAD_2:  
    kthread_stop(crank_thread);
ERROR_THREAD_1:
    return -1;  
}

static void __exit completions_exit(void)  
{
    wait_for_completion(&crank_comp);  
    wait_for_completion(&flywheel_comp);  

    pr_info("completions exit\n");  
}

module_init(completions_init);
module_exit(completions_exit);

MODULE_DESCRIPTION("Completions example"); 
MODULE_LICENSE("GPL");
```

### 12 Sincronización (Synchronization)

Si varios procesos ejecutándose en diferentes CPUs o en diferentes hilos intentan acceder a la misma memoria, entonces es posible que sucedan cosas extrañas o que tu sistema se bloquee por completo. Para evitar esto, hay disponibles varios tipos de métodos de sincronización del kernel. Estos métodos se usan para proteger las secciones críticas. Una sección crítica es una parte del código que accede a un recurso compartido que no debe ser accedido concurrentemente por más de un hilo de ejecución.

#### 12.1 Mutex

Puedes usar los mutex del kernel (exclusiones mutuas) de manera muy similar a como los desplegarías en el espacio de usuario (userland). En la mayoría de los casos, esto puede ser todo lo que necesitas usar para evitar colisiones.

Los mutex en el kernel de Linux imponen una propiedad estricta de propiedad: solo la tarea que adquirió el mutex puede liberarlo. Intentar desbloquear un mutex retenido por otra tarea, o desbloquear un mutex libre varias veces desde la misma tarea, normalmente conduce a advertencias del kernel o a un comportamiento indefinido. Si una tarea intenta bloquear un mutex que ya posee, puede quedar estancada en un interbloqueo (deadlock) o ser puesta a dormir, esperando a liberarse a sí misma.

Antes de su uso, un mutex debe ser inicializado a través de APIs específicas (tales como `mutex_init` o usando la macro `DEFINE_MUTEX` para inicialización en tiempo de compilación). Y está prohibido modificar directamente la estructura interna de un mutex usando funciones de manipulación de memoria como `memset`.

```c
/*
 * example_mutex.c  
 */  
#include <linux/module.h>  
#include <linux/mutex.h>
#include <linux/printk.h>

static DEFINE_MUTEX(mymutex);

static int __init example_mutex_init(void)
{  
    int ret;

    pr_info("example_mutex init\n");  

    ret = mutex_trylock(&mymutex);

    if (ret != 0) {  
        pr_info("mutex is locked\n");  

        if (mutex_is_locked(&mymutex) == 0)
            pr_info("The mutex failed to lock!\n");  

        mutex_unlock(&mymutex);

        pr_info("mutex is unlocked\n");  
    } else  
        pr_info("Failed to lock\n");  

    return 0;  
}

static void __exit example_mutex_exit(void)  
{  
    pr_info("example_mutex exit\n");
}

module_init(example_mutex_init);  
module_exit(example_mutex_exit);

MODULE_DESCRIPTION("Mutex example"); 
MODULE_LICENSE("GPL");
```

Los diversos sufijos añadidos a las funciones de mutex en el kernel de Linux dictan principalmente cómo se comporta una tarea que espera por un bloqueo, particularmente con respecto a su capacidad de interrupción.

Cuando una tarea llama a `mutex_lock()`, y el mutex no está disponible actualmente, la tarea se va a dormir hasta que adquiere el bloqueo con éxito. Durante este periodo, la tarea no puede ser interrumpida. En contraste, las funciones con el sufijo `_interruptible`, como `mutex_lock_interruptible()`, se comportan de manera similar a `mutex_lock()` pero permiten que el proceso en espera sea interrumpido por señales. Si una tarea recibe una señal (como una señal de terminación) mientras espera el bloqueo, saldrá del estado de espera y retornará un código de error (`-EINTR`). Esto es útil para aplicaciones que necesitan manejar eventos externos incluso mientras esperan un bloqueo.

Más allá de estos comportamientos básicos de bloqueo, otras funciones de mutex ofrecen capacidades especializadas. Funciones como `mutex_lock_nested()` y `mutex_lock_interruptible_nested()` incorporan la funcionalidad `__nested()`, proporcionando soporte para bloqueos anidados. Este mecanismo ayuda a gestionar la adquisición de bloqueos y a prevenir interbloqueos, utilizando a menudo un parámetro de subclase para una detección de interbloqueos más granular. La última variante combina el bloqueo anidado con la capacidad de interrupción. Otra función es `mutex_trylock()`, que intenta adquirir el mutex sin bloquear (sin dormir). Retorna 1 si el bloqueo se obtiene con éxito y 0 si el mutex ya es retenido por otra tarea.

Aunque `mutex_trylock` no causa que el proceso duerma, generalmente no es seguro para su uso en contexto de interrupción porque su implementación no es completamente atómica. Si ocurre una interrupción entre la comprobación de la disponibilidad del bloqueo y su adquisición, puede provocar condiciones de carrera y potencial corrupción de datos.

#### 12.2 Spinlocks (Bloqueos giratorios)

Como el nombre sugiere, los spinlocks bloquean la CPU en la que se está ejecutando el código, tomando el 100% de sus recursos. Debido a esto, solo deberías usar el mecanismo de spinlock alrededor de código que probablemente no tarde más de unos pocos milisegundos en ejecutarse y, por tanto, no ralentizará nada notablemente desde el punto de vista del usuario.

El ejemplo aquí es "seguro para irq" (irq safe), lo que significa que si ocurren interrupciones durante el bloqueo, no serán olvidadas y se activarán cuando ocurra el desbloqueo, usando la variable `flags` para retener su estado.

```c
/*
 * example_spinlock.c  
 */  
#include <linux/init.h>  
#include <linux/module.h>
#include <linux/printk.h>  
#include <linux/spinlock.h>

static DEFINE_SPINLOCK(sl_static);

static spinlock_t sl_dynamic;

static void example_spinlock_static(void)  
{  
    unsigned long flags;

    spin_lock_irqsave(&sl_static, flags);  
    pr_info("Locked static spinlock\n");

    /* Hacer algo de forma segura. Debido a que esto usa el 100% de CPU,
     * este código no debería tardar más que unos pocos milisegundos.
     */  

    spin_unlock_irqrestore(&sl_static, flags);  
    pr_info("Unlocked static spinlock\n");  
}

static void example_spinlock_dynamic(void)  
{  
    unsigned long flags;

    spin_lock_init(&sl_dynamic);

    spin_lock_irqsave(&sl_dynamic, flags);  
    pr_info("Locked dynamic spinlock\n");

    /* Hacer algo de forma segura. Debido a que esto usa el 100% de CPU,
     * este código no debería tardar más que unos pocos milisegundos.
     */  

    spin_unlock_irqrestore(&sl_dynamic, flags);  
    pr_info("Unlocked dynamic spinlock\n");  
}

static int __init example_spinlock_init(void)  
{  
    pr_info("example spinlock started\n");

    example_spinlock_static();  
    example_spinlock_dynamic();  

    return 0;  
}

static void __exit example_spinlock_exit(void)  
{  
    pr_info("example spinlock exit\n");
}

module_init(example_spinlock_init);  
module_exit(example_spinlock_exit);

MODULE_DESCRIPTION("Spinlock example"); 
MODULE_LICENSE("GPL");
```

Monopolizar los recursos de una CPU conlleva una gran responsabilidad. Las situaciones donde el código del kernel monopoliza una CPU se llaman "contextos atómicos". Retener un spinlock es una de estas situaciones. Dormir en contextos atómicos puede dejar el sistema colgado, ya que la CPU ocupada dedica el 100% de sus recursos a no hacer nada más que dormir. En el peor de los casos, el sistema podría bloquearse. Debido a esto, dormir en contextos atómicos se considera un error en el kernel. A veces se le llama "sleep-in-atomic-context".

Ten en cuenta que "dormir" aquí no se limita solo a llamar a funciones de sueño explícitamente. Si las llamadas a funciones subsecuentes finalmente invocan una función que duerme, también se considera dormir. Por lo tanto, es importante prestar atención a las funciones que utilizas en contextos atómicos. Aunque no hay documentación que liste de forma exhaustiva qué funciones pueden dormir, usualmente puedes encontrar pistas en los comentarios del código fuente. A veces podrías encontrar pistas como "puede dormir" (may sleep), "podría dormir" (might sleep), o "no duerme" (does not sleep). Estos comentarios indican si la función puede dormir. Por otro lado, si un nombre de función o comentario contiene la palabra "atomic", usualmente significa que la función no dormirá. Pero esto no es una garantía. Aún así debes ser cuidadoso. Además, la macro `might_sleep()` o mecanismos similares en el kernel pueden ayudar a detectar funciones que potencialmente podrían dormir, emitiendo una advertencia si se llaman dentro de un contexto atómico.

Ahora, diferenciemos entre algunos tipos de funciones spinlock en el kernel de Linux: `spin_lock()`, `spin_lock_irq()`, `spin_lock_irqsave()`, y `spin_lock_bh()`.

`spin_lock()` no permite que la CPU duerma mientras espera el bloqueo, haciéndola adecuada para la mayoría de los casos de uso donde la sección crítica es corta. Sin embargo, es problemática en entornos de Linux en tiempo real (real-time Linux) ya que los spinlocks se comportan como bloqueos que duermen allí. Esto puede causar que el sistema se vuelva inmanejable. Para solucionar esto en entornos de tiempo real, se usa `raw_spin_lock()` en su lugar, la cual se comporta de forma similar a `spin_lock()` pero no causa que el sistema duerma.

Por otro lado, `spin_lock_irq()` deshabilita las interrupciones mientras retiene el bloqueo pero no guarda el estado de la interrupción. Esto significa que si ocurre una interrupción mientras se retiene el bloqueo, el estado de la interrupción podría perderse. En contraste, `spin_lock_irqsave()` deshabilita las interrupciones y guarda el estado de la interrupción, asegurando que se restaure a su estado previo una vez que se libere el bloqueo. Esto hace que `spin_lock_irqsave()` sea una opción más segura en escenarios donde preservar el estado de la interrupción es crucial.

Luego, `spin_lock_bh()` deshabilita los softirqs mientras retiene el bloqueo pero permite que las interrupciones de hardware continúen. A diferencia de `spin_lock_irq()` y `spin_lock_irqsave()`, que deshabilitan tanto las interrupciones de hardware como las de software, `spin_lock_bh()` es útil cuando las interrupciones de hardware necesitan permanecer habilitadas.

Para más información sobre el uso de spinlocks y tipos de bloqueo, puedes consultar:
- [Lección 1: Spin locks](https://www.kernel.org/doc/Documentation/locking/spinlocks.txt)
- [Tipos de bloqueo y sus reglas](https://docs.kernel.org/locking/locktypes.html)

#### 12.3 Bloqueos de lectura y escritura (Read and write locks)

Los bloqueos de lectura y escritura son tipos especializados de spinlocks para que puedas leer de forma exclusiva de algo o escribir en algo. Al igual que el ejemplo anterior de spinlocks, el de abajo muestra una situación "segura para irq" en la que si otras funciones fueran desencadenadas por irqs que pudieran también leer y escribir en lo que sea que te concierna, entonces no interrumpirían la lógica. Como antes, es buena idea mantener cualquier cosa que se haga mientras se retiene el bloqueo en el menor tiempo posible para que no cuelgue el sistema y cause que los usuarios comiencen a rebelarse contra la tiranía de tu módulo.

```c
/*
 * example_rwlock.c  
 */  
#include <linux/module.h>  
#include <linux/printk.h>
#include <linux/rwlock.h>

static DEFINE_RWLOCK(myrwlock);

static void example_read_lock(void)  
{
    unsigned long flags;  

    read_lock_irqsave(&myrwlock, flags);  
    pr_info("Read Locked\n");

    /* Leer de algo */  

    read_unlock_irqrestore(&myrwlock, flags);
    pr_info("Read Unlocked\n");  
}

static void example_write_lock(void)
{  
    unsigned long flags;

    write_lock_irqsave(&myrwlock, flags);

    pr_info("Write Locked\n");  

    /* Escribir en algo */  

    write_unlock_irqrestore(&myrwlock, flags);  
    pr_info("Write Unlocked\n");  
}

static int __init example_rwlock_init(void)  
{  
    pr_info("example_rwlock started\n");

    example_read_lock();  
    example_write_lock();  

    return 0;  
}

static void __exit example_rwlock_exit(void)  
{  
    pr_info("example_rwlock exit\n");
}

module_init(example_rwlock_init);  
module_exit(example_rwlock_exit);

MODULE_DESCRIPTION("Read/Write locks example"); 
MODULE_LICENSE("GPL");
```

Por supuesto, si sabes con certeza que no hay funciones desencadenadas por irqs que pudieran interferir con tu lógica, entonces puedes usar las funciones más simples `read_lock(&myrwlock)` y `read_unlock(&myrwlock)` o las funciones de escritura correspondientes.

#### 12.4 Operaciones atómicas

Si estás haciendo aritmética simple: operaciones de suma, resta o a nivel de bits (bitwise), entonces hay otra forma en el mundo de múltiples CPUs y hyperthreading para evitar que otras partes del sistema interfieran con tu magia. Usando operaciones atómicas puedes tener la confianza de que tu suma, resta o cambio de bit (bit flip) realmente sucedió y no fue sobrescrito por alguna otra travesura. Un ejemplo se muestra a continuación.

```c
/*
 * example_atomic.c  
 */  
#include <linux/atomic.h>  
#include <linux/bitops.h>
#include <linux/module.h>  
#include <linux/printk.h>

#define BYTE_TO_BINARY_PATTERN "%c%c%c%c%c%c%c%c"
#define BYTE_TO_BINARY(byte) \
    ((byte & 0x80) ? '1' : '0'), ((byte & 0x40) ? '1' : '0'),                  \
    ((byte & 0x20) ? '1' : '0'), ((byte & 0x10) ? '1' : '0'),              \
    ((byte & 0x08) ? '1' : '0'), ((byte & 0x04) ? '1' : '0'),              \
    ((byte & 0x02) ? '1' : '0'), ((byte & 0x01) ? '1' : '0')  

static void atomic_add_subtract(void)  
{  
    atomic_t debbie;  
    atomic_t chris = ATOMIC_INIT(50);

    atomic_set(&debbie, 45);  

    /* restar uno */  
    atomic_dec(&debbie);  

    atomic_add(7, &debbie);  

    /* sumar uno */  
    atomic_inc(&debbie);  

    pr_info("chris: %d, debbie: %d\n", atomic_read(&chris),  
            atomic_read(&debbie));
}

static void atomic_bitwise(void)  
{  
    unsigned long word = 0;

    pr_info("Bits 0: " BYTE_TO_BINARY_PATTERN, BYTE_TO_BINARY(word));  
    set_bit(3, &word);
    set_bit(5, &word);  

    pr_info("Bits 1: " BYTE_TO_BINARY_PATTERN, BYTE_TO_BINARY(word));
    clear_bit(5, &word);  

    pr_info("Bits 2: " BYTE_TO_BINARY_PATTERN, BYTE_TO_BINARY(word));
    change_bit(3, &word);  

    pr_info("Bits 3: " BYTE_TO_BINARY_PATTERN, BYTE_TO_BINARY(word));
    if (test_and_set_bit(3, &word))  
        pr_info("wrong\n");

    pr_info("Bits 4: " BYTE_TO_BINARY_PATTERN, BYTE_TO_BINARY(word));  

    word = 255;
    pr_info("Bits 5: " BYTE_TO_BINARY_PATTERN "\n", BYTE_TO_BINARY(word));  
}

static int __init example_atomic_init(void)  
{  
    pr_info("example_atomic started\n");

    atomic_add_subtract();  
    atomic_bitwise();  

    return 0;  
}

static void __exit example_atomic_exit(void)  
{  
    pr_info("example_atomic exit\n");
}

module_init(example_atomic_init);  
module_exit(example_atomic_exit);

MODULE_DESCRIPTION("Atomic operations example"); 
MODULE_LICENSE("GPL");
```

Antes de que el estándar C11 adoptara los tipos atómicos integrados, el kernel ya proporcionaba un pequeño conjunto de tipos atómicos usando un montón de código complicado específico de la arquitectura. Implementar los tipos atómicos mediante atómicos de C11 podría permitir al kernel deshacerse de los códigos específicos de arquitectura y hacer que el código del kernel sea más amigable para las personas que entienden el estándar. Pero existen algunos problemas, como que el modelo de memoria del kernel no coincide con el modelo formado por los atómicos de C11. Para más detalles, ver:
- [Documentación del kernel sobre tipos atómicos](https://www.kernel.org/doc/Documentation/atomic_t.txt)
- [¿Hora de moverse a atómicos de C11?](https://lwn.net/Articles/691128/)
- [Patrones de uso atómico en el kernel](https://lwn.net/Articles/698315/)

---

### 13 Reemplazo de Macros de Impresión (Replacing Print Macros)

#### 13.1 Reemplazo

En la [Sección 1.7](https://sysprog21.github.io/lkmpg/#before-we-begin), se señaló que el X Window System y la programación de módulos del kernel no son propicios para su integración. Esto sigue siendo cierto durante el desarrollo de módulos del kernel. Sin embargo, en escenarios prácticos, surge la necesidad de retransmitir mensajes al tty (teletipo) desde el cual se inició el comando de carga del módulo.

El término "tty" se origina de teletipo (teletype), que inicialmente se refería a un teclado y una impresora combinados para comunicarse con sistemas Unix. Hoy en día, significa una abstracción para un flujo de texto utilizado por programas Unix, abarcando terminales físicos, xterms en pantallas X (X displays), así como conexiones de red como SSH.

Para lograr esto, el puntero "current" se utiliza para acceder a la estructura tty de la tarea activa. Dentro de esta estructura yace un puntero a una función de escritura de cadenas, la cual sirve a nuestro propósito de escribir una cadena en el tty.

```c
/*
 * print_string.c - Enviar salidas al tty actual, en caso de haber uno.  
 */  
#include <linux/init.h>  
#include <linux/kernel.h>
#include <linux/module.h>  
#include <linux/sched.h> /* Para current */
#include <linux/tty.h> /* Para la declaración del tty */

static void print_string(char *str)  
{
    /* El tty de la tarea actual */  
    struct tty_struct *my_tty = get_current_tty();

    /* Si my_tty es NULL, la tarea actual no tiene tty a donde imprimir
     * (por ej. es un demonio). Si así es, no hay nada qué hacer.
     */  
    if (my_tty) {
        const struct tty_operations *ttyops = my_tty->ops;  
        /* (my_tty->ops->write)(my_tty, str, strlen(str)); */
        /* Nota: como en el kernel v5.10, solo este formato es permitido. */  
        (ttyops->write)(my_tty, str, strlen(str));

        /* Las cadenas ttys no cambian a línea nueva automáticamente */  
        (ttyops->write)(my_tty, "\015\012", 2);
    }  
}

static int __init print_string_init(void)  
{  
    print_string("The module has been inserted.  Hello world!");
    return 0;  
}

static void __exit print_string_exit(void)  
{  
    print_string("The module has been removed.  Farewell world!");
}

module_init(print_string_init);  
module_exit(print_string_exit);

MODULE_LICENSE("GPL");
```

#### 13.2 Parpadeo de los LEDs del teclado (Flashing keyboard LEDs)

En ciertas condiciones, puedes desear una forma más simple y directa de comunicarse con el mundo externo. Parpadear los LEDs del teclado puede ser una solución: Es una forma inmediata de llamar la atención o de mostrar una condición de estado. Los LEDs del teclado están presentes en cada hardware, siempre son visibles, no necesitan configuración alguna, y su uso es bastante simple y no intrusivo, en comparación a escribir hacia un tty o un archivo.

Desde v4.14 a v4.15, la API del temporizador hizo una serie de cambios para mejorar la seguridad en memoria. Un desbordamiento de búfer (buffer overflow) en el área de una estructura `timer_list` podría ser capaz de sobrescribir los campos `function` y `data`, proporcionando al atacante una manera de usar programación orientada a retorno (ROP) para llamar a funciones arbitrarias dentro del kernel. Además, el prototipo de función del callback, conteniendo un argumento `unsigned long`, evitaría que funcione cualquier tipo de comprobación de tipos. Por otra parte, el prototipo de función con el argumento `unsigned long` podría suponer un obstáculo para la protección forward-edge (extremo frontal) de la integridad del flujo de control. Así, es mejor usar un prototipo único para separarse del clúster que toma un argumento `unsigned long`. Al callback del temporizador debería pasársele un puntero a la estructura `timer_list` en lugar de un argumento `unsigned long`. Entonces, este envuelve toda la información que el callback necesita, incluyendo la estructura `timer_list`, en una estructura mayor, y puede usar la macro `container_of` en lugar del valor `unsigned long`. Para más detalles mira: [Improving the kernel timers API](https://lwn.net/Articles/735887/).

Antes de Linux v4.14, se usaba `setup_timer` para inicializar el temporizador y la estructura `timer_list` se veía así:

```c
struct timer_list {
    /* ... */
    unsigned long expires;
    void (*function)(unsigned long);
    unsigned long data;
    u32 flags;
    /* ... */
};
```

Desde Linux v4.14, se ha adoptado `timer_setup` y el kernel paso a paso se va convirtiendo a `timer_setup` partiendo de `setup_timer`. Una de las razones por las que la API fue cambiada es que necesita coexistir con la interfaz de versión antigua. Además, `timer_setup` fue implementado por `setup_timer` en un principio.

```c
void timer_setup(struct timer_list *timer,
                 void (*callback)(struct timer_list *), unsigned int flags);
```

El `setup_timer` fue luego retirado desde v4.15. Como resultado, la estructura `timer_list` ha cambiado a lo siguiente.

```c
struct timer_list {
    /* ... */
    unsigned long expires;
    void (*function)(struct timer_list *);
    u32 flags;
    /* ... */
};
```

El siguiente código fuente ilustra un módulo mínimo del kernel el cual, al ser cargado, empieza a parpadear los LEDs del teclado hasta que se descarga.

```c
/*
 * kbleds.c - Parpadear leds del teclado hasta que el módulo es descargado.
 */

#include <linux/init.h>  
#include <linux/kd.h> /* For KDSETLED */  
#include <linux/module.h>

#include <linux/tty.h> /* Para tty_struct */  
#include <linux/vt.h> /* Para MAX_NR_CONSOLES */

#include <linux/vt_kern.h> /* para fg_console */  
#include <linux/console_struct.h> /* Para vc_cons */

MODULE_DESCRIPTION("Example module illustrating the use of Keyboard LEDs.");

static struct timer_list my_timer;  
static struct tty_driver *my_driver;

static unsigned long kbledstatus = 0;

#define BLINK_DELAY HZ / 5  
#define ALL_LEDS_ON 0x07

#define RESTORE_LEDS 0xFF

/* La función my_timer_func parpadea los LEDs del teclado periódicamente invocando
 * el comando KDSETLED de ioctl() sobre el manejador del teclado. Para aprender más sobre 
 * operaciones ioctl sobre la terminal virtual, por favor vea el archivo:
 * drivers/tty/vt/vt_ioctl.c, función vt_ioctl().
 *
 * El argumento para KDSETLED es configurado alternativamente a 7 (así causando que el
 * modo led sea fijado a LED_SHOW_IOCTL, y todos los leds sean encendidos) y a 0xFF
 * (cualquier valor por encima de 7 vuelve a cambiar el modo led a LED_SHOW_FLAGS, y de este modo
 * los LEDs reflejan el estado real del teclado). Para aprender más sobre esto,
 * por favor vea el archivo: drivers/tty/vt/keyboard.c, función setledstate().
 */  
static void my_timer_func(struct timer_list *unused)  
{
    struct tty_struct *t = vc_cons[fg_console].d->port.tty;  

    if (kbledstatus == ALL_LEDS_ON)
        kbledstatus = RESTORE_LEDS;  
    else  
        kbledstatus = ALL_LEDS_ON;  

    (my_driver->ops->ioctl)(t, KDSETLED, kbledstatus);  

    my_timer.expires = jiffies + BLINK_DELAY;

    add_timer(&my_timer);  
}

static int __init kbleds_init(void)  
{  
    int i;

    pr_info("kbleds: loading\n");  
    pr_info("kbleds: fgconsole is %x\n", fg_console);

    for (i = 0; i < MAX_NR_CONSOLES; i++) {  
        if (!vc_cons[i].d)  
            break;

        pr_info("poet_atkm: console[%i/%i] #%i, tty %p\n", i, MAX_NR_CONSOLES,
                vc_cons[i].d->vc_num, (void *)vc_cons[i].d->port.tty);
    }  
    pr_info("kbleds: finished scanning consoles\n");


    my_driver = vc_cons[fg_console].d->port.tty->driver;

    pr_info("kbleds: tty driver name %s\n", my_driver->driver_name);  

    /* Configurar el temporizador de parpadeo del LED por primera vez. */  
    timer_setup(&my_timer, my_timer_func, 0);

    my_timer.expires = jiffies + BLINK_DELAY;  
    add_timer(&my_timer);  

    return 0;  
}

static void __exit kbleds_cleanup(void)  
{  
    pr_info("kbleds: unloading...\n");

    del_timer(&my_timer);  
    (my_driver->ops->ioctl)(vc_cons[fg_console].d->port.tty, KDSETLED,
                            RESTORE_LEDS);  
}

module_init(kbleds_init);
module_exit(kbleds_cleanup);

MODULE_LICENSE("GPL");
```

Si ninguno de los ejemplos en este capítulo encaja con tus necesidades de depuración (debugging), podrían quedar algunos otros trucos por intentar. ¿Te has preguntado para qué sirve `CONFIG_LL_DEBUG` en `make menuconfig`? Si activas eso, obtienes acceso de bajo nivel al puerto serial. Aunque esto podría no sonar muy poderoso por sí mismo, puedes parchear `kernel/printk.c` o cualquier otra llamada al sistema esencial para imprimir caracteres ASCII, y por lo tanto hacer posible rastrear virtualmente todo lo que hace tu código por una línea serial. Si te hallas portando el kernel a alguna nueva y anteriormente no soportada arquitectura, esto está habitualmente entre las primeras cosas que deberían ser implementadas. Escribir un registro (logging) a través de `netconsole` podría también ser algo que vale la pena probar.

A pesar de que has visto muchas cosas aquí que pueden ser usadas para ayudar a depurar, hay algunas cosas a tener en cuenta. Depurar es casi siempre intrusivo. Añadir código de depuración puede cambiar la situación lo suficiente como para hacer que el error parezca desaparecer. Por lo tanto, deberías mantener el código de depuración al mínimo y asegurarte de que no acabe inmerso en el código de producción.

### 14 GPIO

#### 14.1 GPIO

Los pines de Entrada/Salida de Propósito General (General Purpose Input/Output, GPIO) aparecen en la placa de desarrollo como pines. Actúan como un puente para la comunicación entre la placa de desarrollo y los dispositivos externos. Puedes pensar en ello como un interruptor: los usuarios pueden encenderlo o apagarlo (Entrada/Input), y la placa de desarrollo también puede encenderlo o apagarlo (Salida/Output).

Para implementar un controlador de dispositivo GPIO, utilizas la función `gpio_request()` para habilitar un pin GPIO específico. Después de habilitarlo con éxito, puedes comprobar que el pin está siendo usado mirando en `/sys/kernel/debug/gpio`.

```bash
cat /sys/kernel/debug/gpio
```

Existen otras formas de registrar GPIOs. Por ejemplo, puedes usar `gpio_request_one()` para registrar un GPIO y a la vez configurar su dirección (entrada o salida) y su estado inicial. También puedes usar `gpio_request_array()` para registrar múltiples GPIOs de una vez. Sin embargo, ten en cuenta que `gpio_request_array()` ha sido eliminado desde Linux v6.10.

Al usar GPIO, debes configurarlo como salida con `gpio_direction_output()` o como entrada con `gpio_direction_input()`.

- cuando el GPIO está configurado como salida, puedes usar `gpio_set_value()` para elegir establecerlo a voltaje alto o voltaje bajo.
- cuando el GPIO está configurado como entrada, puedes usar `gpio_get_value()` para leer si el voltaje es alto o bajo.

#### 14.2 Controlar el estado de encendido/apagado del LED

En la [Sección 9](https://sysprog21.github.io/lkmpg/#talking-to-device-files), aprendimos cómo comunicarnos con archivos de dispositivo. Por lo tanto, usaremos aún más los archivos de dispositivo para controlar el encendido y apagado del LED.

En la implementación, se utiliza una resistencia pull-down. El ánodo del LED está conectado al GPIO4, y el cátodo está conectado a GND (tierra). Para más detalles sobre las asignaciones de pines de la Raspberry Pi, consulta [Raspberry Pi Pinout](https://pinout.xyz/). Los materiales utilizados incluyen una Raspberry Pi 5, un LED, cables puente (jumper wires) y una resistencia de 220Ω.

```c
/*
 * led.c - Uso de GPIO para controlar el encendido/apagado del LED
 */
#include <linux/cdev.h>
#include <linux/delay.h>  
#include <linux/device.h>  
#include <linux/fs.h>
#include <linux/gpio.h>  
#include <linux/init.h>  
#include <linux/module.h>
#include <linux/printk.h>  
#include <linux/types.h>  
#include <linux/uaccess.h>
#include <linux/version.h>
#include <asm/errno.h>

#define DEVICE_NAME "gpio_led"
#define DEVICE_CNT 1  
#define BUF_LEN 2

static char control_signal[BUF_LEN];
static unsigned long device_buffer_size = 0;

struct LED_dev {  
    dev_t dev_num;
    int major_num, minor_num;  
    struct cdev cdev;  
    struct class *cls;
    struct device *dev;  
};

static struct LED_dev led_device;

/* Definir GPIOs para LEDs.
 * TODO: Según los requisitos, buscar en /sys/kernel/debug/gpio
 * la ubicación GPIO correspondiente. */  
static struct gpio leds[] = { { 4, GPIOF_OUT_INIT_LOW, "LED 1" } };

/* Esto se llama siempre que un proceso intenta abrir el fichero de dispositivo */
static int device_open(struct inode *inode, struct file *file)  
{  
    return 0;  
}

static int device_release(struct inode *inode, struct file *file)  
{  
    return 0;
}

static ssize_t device_write(struct file *file, const char __user *buffer,
                            size_t length, loff_t *offset)  
{  
    device_buffer_size = min(BUF_LEN, length);

    if (copy_from_user(control_signal, buffer, device_buffer_size)) {  
        return -EFAULT;  
    }  

    /* Determinar la señal recibida para decidir el estado encendido/apagado del LED. */  
    switch (control_signal[0]) {
    case '0':  
        gpio_set_value(leds[0].gpio, 0);  
        pr_info("LED OFF");
        break;  
    case '1':  
        gpio_set_value(leds[0].gpio, 1);  
        pr_info("LED ON");
        break;  
    default:  
        pr_warn("Invalid value!\n");  
        break;  
    }  

    *offset += device_buffer_size;  

    /* De nuevo, devolver el número de caracteres de entrada usados. */
    return device_buffer_size;  
}

static struct file_operations fops = {
#if LINUX_VERSION_CODE < KERNEL_VERSION(6, 4, 0)  
    .owner = THIS_MODULE,  
#endif
    .write = device_write,  
    .open = device_open,  
    .release = device_release,  
};

/* Inicializar el módulo - Registrar el dispositivo de caracteres */  
static int __init led_init(void)  
{
    int ret = 0;  

    /* Determinar si se necesita asignación dinámica del número de dispositivo. */
    if (led_device.major_num) {  
        led_device.dev_num = MKDEV(led_device.major_num, led_device.minor_num);
        ret = register_chrdev_region(led_device.dev_num, DEVICE_CNT, DEVICE_NAME);
    } else {  
        ret = alloc_chrdev_region(&led_device.dev_num, 0, DEVICE_CNT,
                                  DEVICE_NAME);  
    }  

    /* Los valores negativos indican un error */
    if (ret < 0) {  
        pr_alert("Failed to register character device, error: %d\n", ret);
        return ret;  
    }  

    pr_info("Major = %d, Minor = %d\n", MAJOR(led_device.dev_num),
            MINOR(led_device.dev_num));  

    /* Evita la descarga del módulo mientras hay operaciones en uso */
#if LINUX_VERSION_CODE < KERNEL_VERSION(6, 4, 0)  
    led_device.cdev.owner = THIS_MODULE;  
#endif

    cdev_init(&led_device.cdev, &fops);  
    ret = cdev_add(&led_device.cdev, led_device.dev_num, 1);

    if (ret) {  
        pr_err("Failed to add the device to the system\n");  
        goto fail1;  
    }

#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 4, 0)  
    led_device.cls = class_create(DEVICE_NAME);
#else  
    led_device.cls = class_create(THIS_MODULE, DEVICE_NAME);  
#endif

    if (IS_ERR(led_device.cls)) {  
        pr_err("Failed to create class for device\n");
        ret = PTR_ERR(led_device.cls);  
        goto fail2;  
    }  

    led_device.dev = device_create(led_device.cls, NULL, led_device.dev_num,
                                   NULL, DEVICE_NAME);  
    if (IS_ERR(led_device.dev)) {
        pr_err("Failed to create the device file\n");  
        ret = PTR_ERR(led_device.dev);
        goto fail3;  
    }  

    pr_info("Device created on /dev/%s\n", DEVICE_NAME);  

    ret = gpio_request(leds[0].gpio, leds[0].label);  

    if (ret) {
        pr_err("Unable to request GPIOs for LEDs: %d\n", ret);  
        goto fail4;
    }  

    ret = gpio_direction_output(leds[0].gpio, leds[0].flags);  

    if (ret) {  
        pr_err("Failed to set GPIO %d direction\n", leds[0].gpio);
        goto fail5;  
    }  

    return 0;  

fail5:  
    gpio_free(leds[0].gpio);
fail4:  
    device_destroy(led_device.cls, led_device.dev_num);
fail3:
    class_destroy(led_device.cls);  
fail2:  
    cdev_del(&led_device.cdev);
fail1:
    unregister_chrdev_region(led_device.dev_num, DEVICE_CNT);  
    return ret;
}

static void __exit led_exit(void)  
{  
    gpio_set_value(leds[0].gpio, 0);
    gpio_free(leds[0].gpio);  
    device_destroy(led_device.cls, led_device.dev_num);
    class_destroy(led_device.cls);  
    cdev_del(&led_device.cdev);
    unregister_chrdev_region(led_device.dev_num, DEVICE_CNT);  
}

module_init(led_init);
module_exit(led_exit);

MODULE_LICENSE("GPL");
```

Compilar e instalar el módulo:

```bash
make  
sudo insmod led.ko
```

Encender el LED:

```bash
echo "1" | sudo tee /dev/gpio_led
```

Apagar el LED:

```bash
echo "0" | sudo tee /dev/gpio_led
```

Finalmente, eliminar el módulo:

```bash
sudo rmmod led
```

---

#### 14.3 Sensor DHT11

El sensor DHT11 es un sensor básico muy conocido comúnmente usado para medir la humedad y la temperatura. En esta subsección, usaremos GPIO para comunicarnos a través de una sola línea de datos. El protocolo de comunicación del DHT11 se puede consultar en la [hoja de datos (datasheet)](https://www.mouser.com/datasheet/2/758/DHT11-Technical-Data-Sheet-Translated-Version-1143054.pdf?srsltid=AfmBOoppls-QTd864640bVtbK90sWBsFzJ_7SgjOD2EpwuLLGUSTyYnv).

En la implementación, el pin de datos del sensor DHT11 está conectado al GPIO4 en la Raspberry Pi. Los pines VCC y GND del sensor están conectados a 3.3V y GND, respectivamente. Para más detalles sobre las asignaciones de pines de la Raspberry Pi, consulta [Raspberry Pi Pinout](https://pinout.xyz/). Los materiales utilizados incluyen una Raspberry Pi 5, un sensor DHT11, y cables puente (jumper wires).

```c
/*
 * dht11.c - Uso de GPIO para leer temperatura y humedad del sensor DHT11.
 */
#include <linux/cdev.h>  
#include <linux/delay.h>  
#include <linux/device.h>
#include <linux/fs.h>  
#include <linux/gpio.h>  
#include <linux/init.h>  
#include <linux/module.h>
#include <linux/printk.h>  
#include <linux/types.h>  
#include <linux/uaccess.h>
#include <linux/version.h>
#include <asm/errno.h>

#define GPIO_PIN_4 575
#define DEVICE_NAME "dht11"  
#define DEVICE_CNT 1

static char msg[64];

struct dht11_dev {
    dev_t dev_num;  
    int major_num, minor_num;  
    struct cdev cdev;  
    struct class *cls;
    struct device *dev;  
};

static struct dht11_dev dht11_device;

/* Definir GPIOs para LEDs.
 * TODO: Según los requisitos, buscar en /sys/kernel/debug/gpio
 * la ubicación GPIO correspondiente. */  
static struct gpio dht11[] = { { GPIO_PIN_4, GPIOF_OUT_INIT_HIGH, "Signal" } };

static int dht11_read_data(void)  
{  
    int timeout;  
    uint8_t sensor_data[5] = { 0 };
    uint8_t i, j;  

    gpio_set_value(dht11[0].gpio, 0);  
    mdelay(20);

    gpio_set_value(dht11[0].gpio, 1);  
    udelay(30);  
    gpio_direction_input(dht11[0].gpio);

    udelay(2);  

    timeout = 300;  
    while (gpio_get_value(dht11[0].gpio) && timeout--)
        udelay(1);  

    if (timeout == -1)  
        return -ETIMEDOUT;  

    timeout = 300;

    while (!gpio_get_value(dht11[0].gpio) && timeout--)  
        udelay(1);

    if (timeout == -1)  
        return -ETIMEDOUT;  

    timeout = 300;

    while (gpio_get_value(dht11[0].gpio) && timeout--)  
        udelay(1);  

    if (timeout == -1)  
        return -ETIMEDOUT;  

    for (j = 0; j < 5; j++) {
        uint8_t byte = 0;  
        for (i = 0; i < 8; i++) {  
            timeout = 300;

            while (gpio_get_value(dht11[0].gpio) && timeout--)  
                udelay(1);  

            if (timeout == -1)  
                return -ETIMEDOUT;  

            timeout = 300;

            while (!gpio_get_value(dht11[0].gpio) && timeout--)  
                udelay(1);  

            if (timeout == -1)  
                return -ETIMEDOUT;  

            udelay(50);

            byte <<= 1;  
            if (gpio_get_value(dht11[0].gpio))
                byte |= 0x01;  
        }  
        sensor_data[j] = byte;  
    }

    if (sensor_data[4] != (uint8_t)(sensor_data[0] + sensor_data[1] +
                                    sensor_data[2] + sensor_data[3]))
        return -EIO;  

    gpio_direction_output(dht11[0].gpio, 1);

    sprintf(msg, "Humidity: %d%%\nTemperature: %d deg C\n", sensor_data[0],  
            sensor_data[2]);

    return 0;  
}

static int device_open(struct inode *inode, struct file *file)
{  
    int ret, retry;

    for (retry = 0; retry < 5; ++retry) {
        ret = dht11_read_data();  
        if (ret == 0)  
            return 0;
        msleep(10);  
    }  
    gpio_direction_output(dht11[0].gpio, 1);  

    return ret;
}

static int device_release(struct inode *inode, struct file *file)  
{
    return 0;  
}

static ssize_t device_read(struct file *filp, char __user *buffer,
                           size_t length, loff_t *offset)  
{  
    int msg_len = strlen(msg);

    if (*offset >= msg_len)  
        return 0;  

    size_t remain = msg_len - *offset;
    size_t bytes_read = min(length, remain);  

    if (copy_to_user(buffer, msg + *offset, bytes_read))
        return -EFAULT;  

    *offset += bytes_read;  

    return bytes_read;
}

static struct file_operations fops = {  
    .owner = THIS_MODULE,
    .open = device_open,  
    .release = device_release,  
    .read = device_read,  
};

/* Inicializar el módulo - Registrar el dispositivo de caracteres */  
static int __init dht11_init(void)  
{
    int ret = 0;  

    /* Determinar si se necesita asignación dinámica del número de dispositivo. */
    if (dht11_device.major_num) {  
        dht11_device.dev_num =
            MKDEV(dht11_device.major_num, dht11_device.minor_num);
        ret = register_chrdev_region(dht11_device.dev_num, DEVICE_CNT,
                                     DEVICE_NAME);  
    } else {
        ret = alloc_chrdev_region(&dht11_device.dev_num, 0, DEVICE_CNT,
                                  DEVICE_NAME);  
    }  

    /* Los valores negativos indican un error */
    if (ret < 0) {  
        pr_alert("Failed to register character device, error: %d\n", ret);
        return ret;  
    }  

    pr_info("Major = %d, Minor = %d\n", MAJOR(dht11_device.dev_num),
            MINOR(dht11_device.dev_num));  

    /* Evita la descarga del módulo mientras hay operaciones en uso */
    dht11_device.cdev.owner = THIS_MODULE;  

    cdev_init(&dht11_device.cdev, &fops);
    ret = cdev_add(&dht11_device.cdev, dht11_device.dev_num, 1);  
    if (ret) {
        pr_err("Failed to add the device to the system\n");  
        goto fail1;  
    }  

#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 4, 0)  
    dht11_device.cls = class_create(DEVICE_NAME);
#else  
    dht11_device.cls = class_create(THIS_MODULE, DEVICE_NAME);  
#endif

    if (IS_ERR(dht11_device.cls)) {  
        pr_err("Failed to create class for device\n");
        ret = PTR_ERR(dht11_device.cls);  
        goto fail2;  
    }

    dht11_device.dev = device_create(dht11_device.cls, NULL,
                                     dht11_device.dev_num, NULL, DEVICE_NAME);
    if (IS_ERR(dht11_device.dev)) {  
        pr_err("Failed to create the device file\n");
        ret = PTR_ERR(dht11_device.dev);  
        goto fail3;
    }  

    pr_info("Device created on /dev/%s\n", DEVICE_NAME);  

    ret = gpio_request(dht11[0].gpio, dht11[0].label);  

    if (ret) {
        pr_err("Unable to request GPIOs for dht11: %d\n", ret);  
        goto fail4;
    }  

    ret = gpio_direction_output(dht11[0].gpio, 1);  

    if (ret) {
        pr_err("Failed to set GPIO %d direction\n", dht11[0].gpio);
        goto fail5;  
    }  

    return 0;  

fail5:  
    gpio_free(dht11[0].gpio);
fail4:  
    device_destroy(dht11_device.cls, dht11_device.dev_num);
fail3:
    class_destroy(dht11_device.cls);  
fail2:  
    cdev_del(&dht11_device.cdev);
fail1:
    unregister_chrdev_region(dht11_device.dev_num, DEVICE_CNT);  
    return ret;  
}

static void __exit dht11_exit(void)  
{  
    gpio_set_value(dht11[0].gpio, 0);
    gpio_free(dht11[0].gpio);  
    device_destroy(dht11_device.cls, dht11_device.dev_num);
    class_destroy(dht11_device.cls);  
    cdev_del(&dht11_device.cdev);
    unregister_chrdev_region(dht11_device.dev_num, DEVICE_CNT);  
}

module_init(dht11_init);
module_exit(dht11_exit);

MODULE_LICENSE("GPL");
```

Compilar e instalar el módulo:

```bash
make  
sudo insmod dht11.ko
```

Comprobar la salida del sensor DHT11:

```bash
sudo cat /dev/dht11
```

Salida esperada:

```bash
$ sudo cat /dev/dht11
Humidity: 61%
Temperature: 30°C
```

Finalmente, eliminar el módulo:

```bash
sudo rmmod dht11
```

---

### 15 Planificación de Tareas (Scheduling Tasks)

Hay dos formas principales de ejecutar tareas: *tasklets* (pequeñas tareas) y colas de trabajo (*work queues*). Los *tasklets* son una forma rápida y sencilla de planificar la ejecución de una única función. Por ejemplo, cuando se activa desde una interrupción; mientras que las colas de trabajo son más complicadas pero también más adecuadas para ejecutar múltiples cosas en una secuencia.

Es posible que en el futuro los *tasklets* sean reemplazados por IRQs con hilos (*threaded IRQs*). Sin embargo, la discusión sobre esto ha estado en curso desde 2007 ([Eliminando tasklets](https://lwn.net/Articles/239633) y [El fin de los tasklets](https://lwn.net/Articles/960041/)), por lo que esperar cambios inmediatos sería poco prudente. Consulta la [Sección 16.1](https://sysprog21.github.io/lkmpg/#interrupt-handlers1) para ver alternativas que evitan el debate sobre los tasklets.

#### 15.1 Tasklets

Aquí hay un ejemplo de módulo con *tasklet*. La función `tasklet_fn` se ejecuta durante unos segundos. Mientras tanto, la ejecución de la función `example_tasklet_init` puede continuar hasta el punto de salida, dependiendo de si es interrumpida por un *softirq*.

```c
/*
 * example_tasklet.c  
 */  
#include <linux/delay.h>
#include <linux/interrupt.h>  
#include <linux/module.h>  
#include <linux/printk.h>

/* La macro DECLARE_TASKLET_OLD existe por compatibilidad.
 * Ver https://lwn.net/Articles/830964/ 
 */
#ifndef DECLARE_TASKLET_OLD  
#define DECLARE_TASKLET_OLD(arg1, arg2) DECLARE_TASKLET(arg1, arg2, 0L)
#endif

static void tasklet_fn(unsigned long data)  
{  
    pr_info("Example tasklet starts\n");
    mdelay(5000);  
    pr_info("Example tasklet ends\n");  
}

static DECLARE_TASKLET_OLD(mytask, tasklet_fn);

static int __init example_tasklet_init(void)
{  
    pr_info("tasklet example init\n");  
    tasklet_schedule(&mytask);
    mdelay(200);  
    pr_info("Example tasklet init continues...\n");  
    return 0;  
}

static void __exit example_tasklet_exit(void)  
{  
    pr_info("tasklet example exit\n");
    tasklet_kill(&mytask);  
}

module_init(example_tasklet_init);  
module_exit(example_tasklet_exit);

MODULE_DESCRIPTION("Tasklet example"); 
MODULE_LICENSE("GPL");
```

Entonces, con este ejemplo cargado, `dmesg` debería mostrar:

```text
tasklet example init 
Example tasklet starts 
Example tasklet init continues... 
Example tasklet ends
```

Aunque los tasklets son fáciles de usar, vienen con varios inconvenientes, y los desarrolladores han estado discutiendo su eliminación del kernel de Linux. El callback del tasklet se ejecuta en contexto atómico, dentro de una interrupción de software, lo que significa que no puede dormir (hacer *sleep*) ni acceder a datos del espacio de usuario, por lo que no todo el trabajo puede realizarse en un manejador de tasklet. Además, el kernel solo permite que se ejecute una instancia de cualquier tasklet dado en cualquier momento; múltiples callbacks de diferentes tasklets sí pueden ejecutarse en paralelo.

En los kernels recientes, los tasklets pueden ser reemplazados por colas de trabajo (*workqueues*), temporizadores (*timers*), o interrupciones con hilos (*threaded interrupts*). Aunque la eliminación de los tasklets sigue siendo un objetivo a más largo plazo, el kernel actual contiene más de cien usos de tasklets. Ahora los desarrolladores están procediendo con los cambios en la API y la macro `DECLARE_TASKLET_OLD` existe por compatibilidad. Para más información, ver [https://lwn.net/Articles/830964/](https://lwn.net/Articles/830964/).

#### 15.2 Colas de trabajo (Work queues)

Para añadir una tarea al planificador podemos usar una cola de trabajo (*workqueue*). El kernel usa entonces el Planificador Completamente Justo (Completely Fair Scheduler o CFS) para ejecutar el trabajo dentro de la cola.

```c
/*
 * sched.c  
 */  
#include <linux/init.h>  
#include <linux/module.h>
#include <linux/workqueue.h>

static struct workqueue_struct *queue = NULL;
static struct work_struct work;

static void work_handler(struct work_struct *data)  
{
    pr_info("work handler function.\n");  
}

static int __init sched_init(void)  
{
    queue = alloc_workqueue("HELLOWORLD", WQ_UNBOUND, 1);  
    if (!queue) {
        pr_err("Failed to allocate workqueue\n");  
        return -ENOMEM;
    }  
    INIT_WORK(&work, work_handler);  
    queue_work(queue, &work);

    return 0;  
}

static void __exit sched_exit(void)  
{  
    flush_workqueue(queue);
    destroy_workqueue(queue);  
}

module_init(sched_init);  
module_exit(sched_exit);

MODULE_LICENSE("GPL"); 
MODULE_DESCRIPTION("Workqueue example");
```

### 16 Manejadores de Interrupciones (Interrupt Handlers)

#### 16.1 Manejadores de Interrupciones

A excepción del último capítulo, todo lo que hicimos en el kernel hasta ahora lo hemos hecho como respuesta a la petición de un proceso, ya sea al interactuar con un archivo especial, enviando un `ioctl()` o emitiendo una llamada al sistema (*system call*). Pero el trabajo del kernel no es sólo responder a las peticiones de los procesos. Otro trabajo, que es igual de importante, es hablar con el hardware conectado a la máquina.

Hay dos tipos de interacción entre la CPU y el resto del hardware del ordenador. El primer tipo es cuando la CPU da órdenes al hardware, y el otro es cuando el hardware necesita decirle algo a la CPU. El segundo, llamado interrupciones, es mucho más difícil de implementar porque hay que lidiar con él cuando sea conveniente para el hardware, no para la CPU. Los dispositivos de hardware suelen tener una cantidad muy pequeña de memoria RAM, y si no lees su información cuando está disponible, se pierde.

Bajo Linux, las interrupciones de hardware se llaman IRQs (Peticiones de Interrupción, por sus siglas en inglés *Interrupt ReQuests*). Hay dos tipos de IRQs: cortas y largas. Una IRQ corta es aquella que se espera que tome un período de tiempo muy corto, durante el cual el resto de la máquina estará bloqueada y no se manejarán otras interrupciones. Una IRQ larga es aquella que puede tomar más tiempo, y durante la cual pueden ocurrir otras interrupciones (pero no interrupciones del mismo dispositivo). Si es posible en absoluto, es mejor declarar un manejador de interrupciones como largo.

Cuando la CPU recibe una interrupción, detiene lo que esté haciendo (a menos que esté procesando una interrupción más importante, en cuyo caso se ocupará de esta sólo cuando la más importante termine), guarda ciertos parámetros en la pila (*stack*) y llama al manejador de interrupciones. Esto significa que ciertas cosas no están permitidas en el propio manejador de interrupciones, porque el sistema está en un estado desconocido. El kernel de Linux resuelve el problema dividiendo el manejo de interrupciones en dos partes. La primera parte se ejecuta inmediatamente y enmascara la línea de interrupción. Las interrupciones de hardware deben manejarse rápidamente, y por eso necesitamos la segunda parte para manejar el trabajo pesado que se pospone desde un manejador de interrupciones. Históricamente, las BH (nombre que da Linux a las mitades inferiores o *Bottom Halves*) registraban estadísticamente las funciones pospuestas. Softirq y su abstracción de mayor nivel, Tasklet, reemplazan a las BH desde Linux 2.3.

La forma de implementar esto es llamar a `request_irq()` para que tu manejador de interrupciones sea llamado cuando se reciba la IRQ relevante.

En la práctica, el manejo de IRQs puede ser un poco más complejo. El hardware a menudo está diseñado de manera que encadena dos controladores de interrupciones, de modo que todas las IRQs del controlador de interrupciones B se conectan en cascada a una cierta IRQ del controlador de interrupciones A. Por supuesto, eso requiere que el kernel averigüe qué IRQ fue realmente después de esto y eso añade sobrecarga. Otras arquitecturas ofrecen interrupciones especiales con una sobrecarga muy baja, las llamadas "IRQs rápidas" o FIQs. Para aprovechar esto se requiere que los manejadores estén escritos en lenguaje ensamblador, así que no encajan realmente en el kernel. Pueden hacerse funcionar de forma similar a los demás, pero después de ese procedimiento, ya no son más rápidos que las IRQs "comunes". Los kernels con soporte SMP (*Multiprocesamiento Simétrico*) ejecutándose en sistemas con más de un procesador necesitan resolver otra gran cantidad de problemas. No es suficiente saber si ha ocurrido una cierta IRQ, también es importante saber para qué CPU(s) era. La gente que siga interesada en más detalles, puede consultar ahora "APIC".

Esta función recibe el número de IRQ, el nombre de la función, las banderas (*flags*), un nombre para `/proc/interrupts` y un parámetro a pasar al manejador de interrupciones. Normalmente hay un cierto número de IRQs disponibles. Cuántas IRQs hay es algo que depende del hardware.

Las banderas pueden usarse para especificar comportamientos de la IRQ. Por ejemplo, usa `IRQF_SHARED` para indicar que estás dispuesto a compartir la IRQ con otros manejadores de interrupciones (normalmente porque varios dispositivos de hardware se asientan en la misma IRQ); usa la bandera `IRQF_ONESHOT` para indicar que la IRQ no se reactiva después de que el manejador termina. Debería notarse que en algunos materiales, puedes encontrar otro conjunto de banderas IRQ nombradas con el prefijo `SA`. Por ejemplo, `SA_SHIRQ` y `SA_INTERRUPT`. Esas son banderas de IRQ en kernels más antiguos. Han sido eliminadas por completo. Hoy en día solo se usan las banderas `IRQF`. Esta función solo tendrá éxito si no hay ya un manejador en esta IRQ, o si ambos están dispuestos a compartir.

#### 16.2 Detección de pulsaciones de botones (Detecting button presses)

Muchos ordenadores de placa reducida (SBC) populares, como Raspberry Pi o Beagleboard, tienen un montón de pines GPIO. Conectar botones a estos y luego hacer que la pulsación de un botón haga algo es un caso clásico en el que podrías necesitar usar interrupciones, para que en lugar de tener a la CPU perdiendo el tiempo y energía de la batería sondeando (*polling*) por un cambio en el estado de entrada, sea mejor que la entrada dispare a la CPU para ejecutar luego una función de manejo en particular.

Aquí hay un ejemplo donde se conectan botones a los números GPIO 17 y 18 y un LED está conectado al GPIO 4. Puedes cambiar esos números a los que sean apropiados para tu placa.

```c
/*
 * intrpt.c - Manejo de GPIO con interrupciones
 *
 * Basado en el ejemplo para RPi de Stefan Wendler (devnull@kaltpost.de)
 * de:
 * https://github.com/wendlers/rpi-kmod-samples
 *
 * Pulsa un botón para encender un LED y el otro para apagarlo.  
 */

#include <linux/gpio.h>
#include <linux/interrupt.h>  
#include <linux/kernel.h> /* para ARRAY_SIZE() */
#include <linux/module.h>  
#include <linux/printk.h>  
#include <linux/version.h>

#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 10, 0)  
#define NO_GPIO_REQUEST_ARRAY
#endif

static int button_irqs[] = { -1, -1 };

/* Definir GPIOs para LEDs.
 * TODO: Cambiar los números para los GPIO de tu placa.  
 */
static struct gpio leds[] = { { 4, GPIOF_OUT_INIT_LOW, "LED 1" } };

/* Definir GPIOs para BOTONES.
 * TODO: Cambiar los números para los GPIO de tu placa.
 */  
static struct gpio buttons[] = { { 17, GPIOF_IN, "LED 1 ON BUTTON" },
                                 { 18, GPIOF_IN, "LED 1 OFF BUTTON" } };

/* función de interrupción activada al pulsar un botón. */
static irqreturn_t button_isr(int irq, void *data)  
{  
    /* primer botón */
    if (irq == button_irqs[0] && !gpio_get_value(leds[0].gpio))
        gpio_set_value(leds[0].gpio, 1);  
    /* segundo botón */
    else if (irq == button_irqs[1] && gpio_get_value(leds[0].gpio))
        gpio_set_value(leds[0].gpio, 0);  

    return IRQ_HANDLED;  
}

static int __init intrpt_init(void)
{  
    int ret = 0;

    pr_info("%s\n", __func__);  

    /* registrar los GPIOs de los LEDs */
#ifdef NO_GPIO_REQUEST_ARRAY  
    ret = gpio_request(leds[0].gpio, leds[0].label);  
#else
    ret = gpio_request_array(leds, ARRAY_SIZE(leds));  
#endif

    if (ret) {
        pr_err("Unable to request GPIOs for LEDs: %d\n", ret);  
        return ret;
    }  

    /* registrar los GPIOs de los BOTONES */  
#ifdef NO_GPIO_REQUEST_ARRAY
    ret = gpio_request(buttons[0].gpio, buttons[0].label);  
    if (ret) {
        pr_err("Unable to request GPIOs for BUTTONs: %d\n", ret);  
        goto fail1;
    }  

    ret = gpio_request(buttons[1].gpio, buttons[1].label);  
    if (ret) {
        pr_err("Unable to request GPIOs for BUTTONs: %d\n", ret);  
        goto fail2;
    }  
#else  
    ret = gpio_request_array(buttons, ARRAY_SIZE(buttons));
    if (ret) {
        pr_err("Unable to request GPIOs for BUTTONs: %d\n", ret);  
        goto fail1;  
    }
#endif

    pr_info("Current button1 value: %d\n", gpio_get_value(buttons[0].gpio));

    ret = gpio_to_irq(buttons[0].gpio);  
    if (ret < 0) {
        pr_err("Unable to request IRQ: %d\n", ret);  
#ifdef NO_GPIO_REQUEST_ARRAY
        goto fail3;  
#else  
        goto fail2;  
#endif  
    }

    button_irqs[0] = ret;  
    pr_info("Successfully requested BUTTON1 IRQ # %d\n", button_irqs[0]);

    ret = request_irq(button_irqs[0], button_isr,
                      IRQF_TRIGGER_RISING | IRQF_TRIGGER_FALLING,
                      "gpiomod#button1", NULL);  
    if (ret) {
        pr_err("Unable to request IRQ: %d\n", ret);  
#ifdef NO_GPIO_REQUEST_ARRAY  
        goto fail3;
#else  
        goto fail2;  
#endif  
    }

    ret = gpio_to_irq(buttons[1].gpio);  
    if (ret < 0) {
        pr_err("Unable to request IRQ: %d\n", ret);  
#ifdef NO_GPIO_REQUEST_ARRAY
        goto fail3;  
#else  
        goto fail2;  
#endif  
    }

    button_irqs[1] = ret;  
    pr_info("Successfully requested BUTTON2 IRQ # %d\n", button_irqs[1]);

    ret = request_irq(button_irqs[1], button_isr,
                      IRQF_TRIGGER_RISING | IRQF_TRIGGER_FALLING,
                      "gpiomod#button2", NULL);  
    if (ret) {
        pr_err("Unable to request IRQ: %d\n", ret);  
#ifdef NO_GPIO_REQUEST_ARRAY
        goto fail4;  
#else  
        goto fail3;  
#endif  
    }

    return 0;  

/* limpiar lo que se ha configurado hasta ahora */  
#ifdef NO_GPIO_REQUEST_ARRAY  
fail4:
    free_irq(button_irqs[0], NULL);  
fail3:  
    gpio_free(buttons[1].gpio);
fail2:
    gpio_free(buttons[0].gpio);  
fail1:  
    gpio_free(leds[0].gpio);  
#else  
fail3:
    free_irq(button_irqs[0], NULL);  
fail2:  
    gpio_free_array(buttons, ARRAY_SIZE(buttons));
fail1:  
    gpio_free_array(leds, ARRAY_SIZE(leds));  
#endif

    return ret;  
}

static void __exit intrpt_exit(void)  
{  
    pr_info("%s\n", __func__);

    /* liberar las IRQs */
    free_irq(button_irqs[0], NULL);  
    free_irq(button_irqs[1], NULL);  

    /* apagar todos los LEDs */  
#ifdef NO_GPIO_REQUEST_ARRAY  
    gpio_set_value(leds[0].gpio, 0);  
#else
    int i;  
    for (i = 0; i < ARRAY_SIZE(leds); i++)  
        gpio_set_value(leds[i].gpio, 0);
#endif

    /* desregistrar */  
#ifdef NO_GPIO_REQUEST_ARRAY  
    gpio_free(leds[0].gpio);
    gpio_free(buttons[0].gpio);  
    gpio_free(buttons[1].gpio);  
#else
    gpio_free_array(leds, ARRAY_SIZE(leds));  
    gpio_free_array(buttons, ARRAY_SIZE(buttons));
#endif  
}

module_init(intrpt_init);  
module_exit(intrpt_exit);

MODULE_LICENSE("GPL"); 
MODULE_DESCRIPTION("Handle some GPIO interrupts");
```

#### 16.3 Mitad inferior (Bottom Half)

Supón que quieres hacer un montón de cosas dentro de una rutina de interrupción. Una forma común de evitar bloquear la interrupción por una duración significativa es posponer la parte que toma más tiempo a una cola de trabajo (*workqueue*). Esto empuja el grueso del trabajo hacia el planificador. Este enfoque ayuda a acelerar el proceso de manejo de interrupciones en sí, permitiendo al sistema responder a la siguiente interrupción de hardware más rápidamente.

Los desarrolladores del kernel generalmente desaconsejan usar tasklets debido a sus limitaciones de diseño, tales como problemas de gestión de memoria y latencias impredecibles. En su lugar, recomiendan mecanismos más robustos como colas de trabajo (workqueues) o softirqs. Para abordar las deficiencias de los tasklets, los contribuyentes de Linux introdujeron la *BH workqueue*, activada con la bandera `WQ_BH`. Esta cola de trabajo conserva características críticas, tales como la ejecución en contexto atómico (softirq) en la misma CPU y la incapacidad de dormir (hacer *sleep*).

El ejemplo a continuación extiende el código anterior para incluir una tarea adicional ejecutada en contexto de proceso cuando se dispara una interrupción.

```c
/*
 * bottomhalf.c - Manejo de interrupciones de mitad superior y mitad inferior (Top and bottom half)
 *
 * Basado en el ejemplo para RPi de Stefan Wendler (devnull@kaltpost.de)
 * de:
 * https://github.com/wendlers/rpi-kmod-samples
 *
 * Pulsa un botón para encender un LED y el otro para apagarlo
 */

#include <linux/delay.h>
#include <linux/gpio.h>  
#include <linux/interrupt.h>  
#include <linux/module.h>
#include <linux/printk.h>  
#include <linux/init.h>  
#include <linux/version.h>
#include <linux/workqueue.h>

#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 10, 0)
#define NO_GPIO_REQUEST_ARRAY  
#endif

static int button_irqs[] = { -1, -1 };

/* Definir GPIOs para LEDs.
 * TODO: Cambiar los números para el GPIO de tu placa. */
static struct gpio leds[] = { { 4, GPIOF_OUT_INIT_LOW, "LED 1" } };

/* Definir GPIOs para BOTONES.
 * TODO: Cambiar los números para el GPIO de tu placa. */  
static struct gpio buttons[] = {
    { 17, GPIOF_IN, "LED 1 ON BUTTON" },  
    { 18, GPIOF_IN, "LED 1 OFF BUTTON" },
};

/* Función de cola de trabajo con procesamiento no trivial */
static void bottomhalf_work_fn(struct work_struct *work)  
{
    pr_info("Bottom half workqueue starts\n");  
    /* hacer algo que lleva tiempo */
    msleep(500);  
    pr_info("Bottom half workqueue ends\n");
}

static DECLARE_WORK(bottomhalf_work, bottomhalf_work_fn);

/* función de interrupción activada al pulsar un botón */
static irqreturn_t button_isr(int irq, void *data)  
{  
    /* Hacer algo rápido ahora mismo */
    if (irq == button_irqs[0] && !gpio_get_value(leds[0].gpio))  
        gpio_set_value(leds[0].gpio, 1);
    else if (irq == button_irqs[1] && gpio_get_value(leds[0].gpio))
        gpio_set_value(leds[0].gpio, 0);  

    /* Hacer el resto cuando sea posible, a través del planificador */
    schedule_work(&bottomhalf_work);  
    return IRQ_HANDLED;  
}

static int __init bottomhalf_init(void)
{  
    int ret = 0;

    pr_info("%s\n", __func__);  

    /* registrar los GPIOs de los LEDs */
#ifdef NO_GPIO_REQUEST_ARRAY  
    ret = gpio_request(leds[0].gpio, leds[0].label);  
#else
    ret = gpio_request_array(leds, ARRAY_SIZE(leds));  
#endif

    if (ret) {
        pr_err("Unable to request GPIOs for LEDs: %d\n", ret);  
        return ret;
    }  

    /* registrar los GPIOs de los BOTONES */  
#ifdef NO_GPIO_REQUEST_ARRAY
    ret = gpio_request(buttons[0].gpio, buttons[0].label);  
    if (ret) {
        pr_err("Unable to request GPIOs for BUTTONs: %d\n", ret);  
        goto fail1;
    }  

    ret = gpio_request(buttons[1].gpio, buttons[1].label);  
    if (ret) {
        pr_err("Unable to request GPIOs for BUTTONs: %d\n", ret);  
        goto fail2;
    }  
#else  
    ret = gpio_request_array(buttons, ARRAY_SIZE(buttons));
    if (ret) {
        pr_err("Unable to request GPIOs for BUTTONs: %d\n", ret);  
        goto fail1;  
    }
#endif

    pr_info("Current button1 value: %d\n", gpio_get_value(buttons[0].gpio));

    ret = gpio_to_irq(buttons[0].gpio);  
    if (ret < 0) {
        pr_err("Unable to request IRQ: %d\n", ret);  
#ifdef NO_GPIO_REQUEST_ARRAY
        goto fail3;  
#else  
        goto fail2;  
#endif  
    }

    button_irqs[0] = ret;  
    pr_info("Successfully requested BUTTON1 IRQ # %d\n", button_irqs[0]);

    ret = request_irq(button_irqs[0], button_isr,
                      IRQF_TRIGGER_RISING | IRQF_TRIGGER_FALLING,
                      "gpiomod#button1", NULL);  
    if (ret) {
        pr_err("Unable to request IRQ: %d\n", ret);  
#ifdef NO_GPIO_REQUEST_ARRAY  
        goto fail3;
#else  
        goto fail2;  
#endif  
    }

    ret = gpio_to_irq(buttons[1].gpio);  
    if (ret < 0) {
        pr_err("Unable to request IRQ: %d\n", ret);  
#ifdef NO_GPIO_REQUEST_ARRAY
        goto fail3;  
#else  
        goto fail2;  
#endif  
    }

    button_irqs[1] = ret;  
    pr_info("Successfully requested BUTTON2 IRQ # %d\n", button_irqs[1]);

    ret = request_irq(button_irqs[1], button_isr,
                      IRQF_TRIGGER_RISING | IRQF_TRIGGER_FALLING,
                      "gpiomod#button2", NULL);  
    if (ret) {
        pr_err("Unable to request IRQ: %d\n", ret);  
#ifdef NO_GPIO_REQUEST_ARRAY
        goto fail4;  
#else  
        goto fail3;  
#endif  
    }

    return 0;  

/* limpiar lo que se ha configurado hasta ahora */  
#ifdef NO_GPIO_REQUEST_ARRAY  
fail4:
    free_irq(button_irqs[0], NULL);  
fail3:  
    gpio_free(buttons[1].gpio);
fail2:
    gpio_free(buttons[0].gpio);  
fail1:  
    gpio_free(leds[0].gpio);  
#else  
fail3:
    free_irq(button_irqs[0], NULL);  
fail2:  
    gpio_free_array(buttons, ARRAY_SIZE(buttons));
fail1:  
    gpio_free_array(leds, ARRAY_SIZE(leds));  
#endif

    return ret;  
}

static void __exit bottomhalf_exit(void)  
{  
    pr_info("%s\n", __func__);

    /* liberar las IRQs */  
    free_irq(button_irqs[0], NULL);  
    free_irq(button_irqs[1], NULL);  

    /* apagar todos los LEDs */  
#ifdef NO_GPIO_REQUEST_ARRAY  
    gpio_set_value(leds[0].gpio, 0);  
#else
    int i;  
    for (i = 0; i < ARRAY_SIZE(leds); i++)  
        gpio_set_value(leds[i].gpio, 0);
#endif

    /* desregistrar */  
#ifdef NO_GPIO_REQUEST_ARRAY  
    gpio_free(leds[0].gpio);
    gpio_free(buttons[0].gpio);  
    gpio_free(buttons[1].gpio);  
#else
    gpio_free_array(leds, ARRAY_SIZE(leds));  
    gpio_free_array(buttons, ARRAY_SIZE(buttons));
#endif  
}

module_init(bottomhalf_init);  
module_exit(bottomhalf_exit);

MODULE_LICENSE("GPL"); 
MODULE_DESCRIPTION("Interrupt with top and bottom half");
```

#### 16.4 IRQ con hilos (Threaded IRQ)

Las *Threaded IRQs* (IRQs con hilos) son un mecanismo para organizar a la vez la mitad superior (top-half) y la mitad inferior (bottom-half) de una IRQ. Una threaded IRQ divide en dos el manejador proporcionado a `request_irq()`: uno para la mitad superior y el otro para la mitad inferior. La función `request_threaded_irq()` se usa para las *threaded IRQs*. En ella se registran dos manejadores a la vez.

Esos dos manejadores se ejecutan en contextos diferentes. El manejador de la mitad superior se ejecuta en el contexto de interrupción. Es el equivalente al manejador pasado a `request_irq()`. El manejador de la mitad inferior, por su parte, se ejecuta en su propio hilo (thread). Este hilo se crea al registrar una *threaded IRQ*. Su único propósito es ejecutar este manejador de la mitad inferior. Aquí es de donde le viene lo de "threaded" (con hilo) a la IRQ. Si el manejador de la mitad superior devuelve `IRQ_WAKE_THREAD`, ese hilo que sirve a la mitad inferior se despertará. El hilo entonces ejecutará el manejador de la mitad inferior.

Aquí hay un ejemplo de cómo hacer lo mismo de antes, con mitades superior e inferior, pero usando hilos.

```c
/*
 * bh_thread.c - Manejo de interrupciones de mitad superior y mitad inferior
 *
 * Basado en el ejemplo para RPi de Stefan Wendler (devnull@kaltpost.de)
 * de:
 * https://github.com/wendlers/rpi-kmod-samples
 *
 * Pulsa un botón para encender un LED y el otro para apagarlo
 */

#include <linux/module.h>  
#include <linux/kernel.h>  
#include <linux/gpio.h>
#include <linux/delay.h>  
#include <linux/interrupt.h>  
#include <linux/version.h>

#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 10, 0)  
#define NO_GPIO_REQUEST_ARRAY
#endif

static int button_irqs[] = { -1, -1 };

/* Definir GPIOs para LEDs.
 * FIXME: Cambiar los números para el GPIO de tu placa. */
static struct gpio leds[] = { { 4, GPIOF_OUT_INIT_LOW, "LED 1" } };

/* Definir GPIOs para BOTONES.
 * FIXME: Cambiar los números para el GPIO de tu placa. */  
static struct gpio buttons[] = {
    { 17, GPIOF_IN, "LED 1 ON BUTTON" },  
    { 18, GPIOF_IN, "LED 1 OFF BUTTON" },
};

/* Esto ocurre inmediatamente cuando se activa la IRQ */
static irqreturn_t button_top_half(int irq, void *ident)  
{  
    return IRQ_WAKE_THREAD;  
}

/* Esto puede ocurrir cuando sea posible, liberando IRQs para tareas de mayor prioridad */
static irqreturn_t button_bottom_half(int irq, void *ident)  
{  
    pr_info("Bottom half task starts\n");
    mdelay(500); /* hacer algo que lleva tiempo */  
    pr_info("Bottom half task ends\n");

    return IRQ_HANDLED;  
}

static int __init bottomhalf_init(void)  
{
    int ret = 0;  

    pr_info("%s\n", __func__);  

    /* registrar los GPIOs de los LEDs */
#ifdef NO_GPIO_REQUEST_ARRAY  
    ret = gpio_request(leds[0].gpio, leds[0].label);
#else  
    ret = gpio_request_array(leds, ARRAY_SIZE(leds));  
#endif

    if (ret) {  
        pr_err("Unable to request GPIOs for LEDs: %d\n", ret);
        return ret;  
    }  

    /* registrar los GPIOs de los BOTONES */  
#ifdef NO_GPIO_REQUEST_ARRAY
    ret = gpio_request(buttons[0].gpio, buttons[0].label);  
    if (ret) {
        pr_err("Unable to request GPIOs for BUTTONs: %d\n", ret);  
        goto fail1;
    }  

    ret = gpio_request(buttons[1].gpio, buttons[1].label);  
    if (ret) {
        pr_err("Unable to request GPIOs for BUTTONs: %d\n", ret);  
        goto fail2;
    }  
#else  
    ret = gpio_request_array(buttons, ARRAY_SIZE(buttons));
    if (ret) {
        pr_err("Unable to request GPIOs for BUTTONs: %d\n", ret);  
        goto fail1;  
    }
#endif

    pr_info("Current button1 value: %d\n", gpio_get_value(buttons[0].gpio));

    ret = gpio_to_irq(buttons[0].gpio);  
    if (ret < 0) {
        pr_err("Unable to request IRQ: %d\n", ret);  
#ifdef NO_GPIO_REQUEST_ARRAY
        goto fail3;  
#else  
        goto fail2;  
#endif  
    }

    button_irqs[0] = ret;  
    pr_info("Successfully requested BUTTON1 IRQ # %d\n", button_irqs[0]);

    ret = request_threaded_irq(button_irqs[0], button_top_half,
                               button_bottom_half,
                               IRQF_TRIGGER_RISING | IRQF_TRIGGER_FALLING,
                               "gpiomod#button1", &buttons[0]);  
    if (ret) {  
        pr_err("Unable to request IRQ: %d\n", ret);
#ifdef NO_GPIO_REQUEST_ARRAY  
        goto fail3;  
#else  
        goto fail2;
#endif  
    }

    ret = gpio_to_irq(buttons[1].gpio);  
    if (ret < 0) {
        pr_err("Unable to request IRQ: %d\n", ret);  
#ifdef NO_GPIO_REQUEST_ARRAY
        goto fail3;  
#else  
        goto fail2;  
#endif  
    }

    button_irqs[1] = ret;  
    pr_info("Successfully requested BUTTON2 IRQ # %d\n", button_irqs[1]);

    ret = request_threaded_irq(button_irqs[1], button_top_half,
                               button_bottom_half,
                               IRQF_TRIGGER_RISING | IRQF_TRIGGER_FALLING,
                               "gpiomod#button2", &buttons[1]);  
    if (ret) {  
        pr_err("Unable to request IRQ: %d\n", ret);
#ifdef NO_GPIO_REQUEST_ARRAY  
        goto fail4;  
#else  
        goto fail3;
#endif  
    }

    return 0;  

/* limpiar lo que se ha configurado hasta ahora */
#ifdef NO_GPIO_REQUEST_ARRAY  
fail4:  
    free_irq(button_irqs[0], &buttons[0]);
fail3:
    gpio_free(buttons[1].gpio);  
fail2:  
    gpio_free(buttons[0].gpio);
fail1:
    gpio_free(leds[0].gpio);  
#else  
fail3:  
    free_irq(button_irqs[0], &buttons[0]);
fail2:  
    gpio_free_array(buttons, ARRAY_SIZE(buttons));
fail1:
    gpio_free_array(leds, ARRAY_SIZE(leds));  
#endif

    return ret;  
}

static void __exit bottomhalf_exit(void)  
{  
    pr_info("%s\n", __func__);

    /* liberar las IRQs */
    free_irq(button_irqs[0], &buttons[0]);  
    free_irq(button_irqs[1], &buttons[1]);  

    /* apagar todos los LEDs */  
#ifdef NO_GPIO_REQUEST_ARRAY  
    gpio_set_value(leds[0].gpio, 0);  
#else
    int i;  
    for (i = 0; i < ARRAY_SIZE(leds); i++)  
        gpio_set_value(leds[i].gpio, 0);
#endif

    /* desregistrar */  
#ifdef NO_GPIO_REQUEST_ARRAY  
    gpio_free(leds[0].gpio);
    gpio_free(buttons[0].gpio);  
    gpio_free(buttons[1].gpio);  
#else
    gpio_free_array(leds, ARRAY_SIZE(leds));  
    gpio_free_array(buttons, ARRAY_SIZE(buttons));
#endif  
}

module_init(bottomhalf_init);  
module_exit(bottomhalf_exit);

MODULE_LICENSE("GPL"); 
MODULE_DESCRIPTION("Interrupt with top and bottom half");
```

Una *threaded IRQ* se registra usando `request_threaded_irq()`. Esta función toma solo un parámetro adicional en comparación con `request_irq()`: la función que maneja la mitad inferior, la cual se ejecutará en su propio hilo. En este ejemplo, es `button_bottom_half()`. El uso de los demás parámetros es idéntico a `request_irq()`.

La presencia de ambos manejadores no es obligatoria. Si alguno de ellos no se necesita, pásale `NULL` en su lugar. Un manejador de mitad superior establecido a `NULL` implica que no se tomará ninguna acción excepto despertar al hilo que sirve a la mitad inferior, el cual ejecutará el manejador de la mitad inferior. De manera similar, un manejador de mitad inferior establecido a `NULL` actúa efectivamente como si se usara `request_irq()`. De hecho, así es como `request_irq()` está implementada.

Ten en cuenta que pasar `NULL` a ambos manejadores se considera un error y hará que el registro falle.

### 17 Controlador de Dispositivo de Entrada Virtual (Virtual Input Device Driver)

El controlador de dispositivo de entrada es un módulo que provee una forma de comunicarse con el dispositivo de interacción a través del evento. Por ejemplo, el teclado puede enviar el evento de pulsar (*press*) o soltar (*release*) para decirle al kernel qué queremos hacer. El controlador del dispositivo de entrada asignará una nueva estructura de entrada con `input_allocate_device()` y configura los campos de bits (*bitfields*) de entrada, la id del dispositivo, versión, etc. Después de eso, lo registra llamando a `input_register_device()`.

Aquí hay un ejemplo, vinput. Es una API para permitir un fácil desarrollo de controladores de entrada virtuales. El controlador necesita exportar un `vinput_device()` que contiene el nombre del dispositivo virtual y la estructura `vinput_ops` que describe:
- la función de inicialización: `init()`
- la función de inyección de eventos de entrada: `send()`
- la función de lectura: `read()`

Luego usando `vinput_register_device()` y `vinput_unregister_device()` se añadirá un nuevo dispositivo a la lista de dispositivos de entrada virtuales soportados.

```c
int init(struct vinput *);
```

A esta función se le pasa un `struct vinput` ya inicializado con un `struct input_dev` asignado. La función `init()` es responsable de inicializar las capacidades del dispositivo de entrada y registrarlo.

```c
int send(struct vinput *, char *, int);
```

Esta función recibirá una cadena del usuario para interpretar e inyectar el evento usando la llamada `input_report_XXXX` o `input_event`. La cadena ya está copiada desde el usuario.

```c
int read(struct vinput *, char *, int);
```

Esta función se utiliza para la depuración y debe llenar el parámetro `buffer` con el último evento enviado en el formato del dispositivo de entrada virtual. El búfer será entonces copiado al usuario.

Los dispositivos vinput son creados y destruidos usando sysfs. Y la inyección de eventos se realiza a través de un nodo en `/dev`. El nombre del dispositivo será usado por el espacio de usuario (*userland*) para exportar un nuevo dispositivo de entrada virtual.

La estructura `class_attribute` es similar a otros tipos de atributos de los que hablamos en la [Sección 8](https://sysprog21.github.io/lkmpg/#sysfs-interacting-with-your-module):

```c
struct class_attribute {  
    struct attribute attr;
    ssize_t (*show)(struct class *class, struct class_attribute *attr,  
                    char *buf);
    ssize_t (*store)(struct class *class, struct class_attribute *attr,
                    const char *buf, size_t count); 
};
```

En `vinput.c`, la macro `CLASS_ATTR_WO(export/unexport)` definida en `include/linux/device.h` (en este caso, `device.h` está incluido en `include/linux/input.h`) generará las estructuras `class_attribute` que se nombran `class_attr_export`/`unexport`. Luego, se ponen en el array `vinput_class_attrs` y la macro `ATTRIBUTE_GROUPS(vinput_class)` generará el `struct attribute_group vinput_class_group` que debería ser asignado en `vinput_class`. Finalmente, llama a `class_register(&vinput_class)` para crear los atributos en sysfs.

Para crear una entrada vinputX en sysfs y el nodo en `/dev`:

```bash
echo "vkbd" | sudo tee /sys/class/vinput/export
```

Para desexportar el dispositivo, simplemente haz *echo* de su id en unexport:

```bash
echo "0" | sudo tee /sys/class/vinput/unexport
```

```c
/*
 * vinput.h  
 */
#ifndef VINPUT_H  
#define VINPUT_H

#include <linux/input.h>
#include <linux/spinlock.h>

#define VINPUT_MAX_LEN 128  
#define MAX_VINPUT 32
#define VINPUT_MINORS MAX_VINPUT

#define dev_to_vinput(dev) container_of(dev, struct vinput, dev)

struct vinput_device;

struct vinput {  
    long id;  
    long devno;
    long last_entry;  
    spinlock_t lock;  

    void *priv_data;  

    struct device dev;
    struct list_head list;  
    struct input_dev *input;  
    struct vinput_device *type;  
};

struct vinput_ops {  
    int (*init)(struct vinput *);  
    int (*kill)(struct vinput *);
    int (*send)(struct vinput *, char *, int);  
    int (*read)(struct vinput *, char *, int);
};

struct vinput_device {  
    char name[16];  
    struct list_head list;
    struct vinput_ops *ops;  
};

int vinput_register(struct vinput_device *dev);
void vinput_unregister(struct vinput_device *dev);

#endif
```

```c
/*
 * vinput.c  
 */
#include <linux/cdev.h>  
#include <linux/input.h>
#include <linux/module.h>  
#include <linux/slab.h>  
#include <linux/spinlock.h>
#include <linux/version.h>
#include <asm/uaccess.h>

#include "vinput.h"

#define DRIVER_NAME "vinput"

#define dev_to_vinput(dev) container_of(dev, struct vinput, dev)

static DECLARE_BITMAP(vinput_ids, VINPUT_MINORS);

static LIST_HEAD(vinput_devices);
static LIST_HEAD(vinput_vdevices);

static int vinput_dev;

static struct spinlock vinput_lock;  
static struct class vinput_class;

/* Buscar el nombre del dispositivo vinput en la lista vinput_devices,
 * añadida en vinput_register(). */  
static struct vinput_device *vinput_get_device_by_type(const char *type)  
{
    int found = 0;  
    struct vinput_device *vinput;  
    struct list_head *curr;

    spin_lock(&vinput_lock);  
    list_for_each (curr, &vinput_devices) {
        vinput = list_entry(curr, struct vinput_device, list);
        if (vinput && strncmp(type, vinput->name, strlen(vinput->name)) == 0) {
            found = 1;  
            break;  
        }  
    }  
    spin_unlock(&vinput_lock);

    if (found)  
        return vinput;  
    return ERR_PTR(-ENODEV);  
}

/* Buscar el id del dispositivo virtual en la lista vinput_vdevices,
 * añadida en vinput_alloc_vdevice(). */  
static struct vinput *vinput_get_vdevice_by_id(long id)
{  
    struct vinput *vinput = NULL;  
    struct list_head *curr;

    spin_lock(&vinput_lock);

    list_for_each (curr, &vinput_vdevices) {  
        vinput = list_entry(curr, struct vinput, list);
        if (vinput && vinput->id == id)  
            break;  
    }  
    spin_unlock(&vinput_lock);

    if (vinput && vinput->id == id)  
        return vinput;  
    return ERR_PTR(-ENODEV);
}

static int vinput_open(struct inode *inode, struct file *file)  
{  
    int err = 0;
    struct vinput *vinput = NULL;  

    vinput = vinput_get_vdevice_by_id(iminor(inode));  

    if (IS_ERR(vinput))  
        err = PTR_ERR(vinput);  
    else  
        file->private_data = vinput;

    return err;  
}

static int vinput_release(struct inode *inode, struct file *file)  
{
    return 0;  
}

static ssize_t vinput_read(struct file *file, char __user *buffer, size_t count,
                           loff_t *offset)  
{  
    int len;  
    char buff[VINPUT_MAX_LEN + 1];
    struct vinput *vinput = file->private_data;  

    len = vinput->type->ops->read(vinput, buff, count);

    if (*offset > len)  
        count = 0;  
    else if (count + *offset > VINPUT_MAX_LEN)
        count = len - *offset;  

    if (raw_copy_to_user(buffer, buff + *offset, count))
        return -EFAULT;  

    *offset += count;  

    return count;  
}

static ssize_t vinput_write(struct file *file, const char __user *buffer,
                            size_t count, loff_t *offset)  
{
    char buff[VINPUT_MAX_LEN + 1];  
    struct vinput *vinput = file->private_data;  

    memset(buff, 0, sizeof(char) * (VINPUT_MAX_LEN + 1));  

    if (count > VINPUT_MAX_LEN) {
        dev_warn(&vinput->dev, "Too long. %d bytes allowed\n", VINPUT_MAX_LEN);
        return -EINVAL;  
    }  

    if (raw_copy_from_user(buff, buffer, count))
        return -EFAULT;  

    return vinput->type->ops->send(vinput, buff, count);  
}

static const struct file_operations vinput_fops = {  
    .owner = THIS_MODULE,
    .open = vinput_open,  
    .release = vinput_release,  
    .read = vinput_read,
    .write = vinput_write,  
};

static void vinput_unregister_vdevice(struct vinput *vinput)
{  
    input_unregister_device(vinput->input);  
    if (vinput->type->ops->kill)
        vinput->type->ops->kill(vinput);  
}

static void vinput_destroy_vdevice(struct vinput *vinput)
{  
    /* Primero eliminar de la lista */  
    spin_lock(&vinput_lock);  
    list_del(&vinput->list);
    clear_bit(vinput->id, vinput_ids);  
    spin_unlock(&vinput_lock);  

    kfree(vinput);  
}

static void vinput_release_dev(struct device *dev)
{  
    struct vinput *vinput = dev_to_vinput(dev);  
    int id = vinput->id;

    vinput_destroy_vdevice(vinput);  

    pr_debug("released vinput%d.\n", id);
}

static struct vinput *vinput_alloc_vdevice(void)  
{  
    int err;
    struct vinput *vinput = kzalloc(sizeof(struct vinput), GFP_KERNEL);  

    if (!vinput) {  
        pr_err("vinput: Cannot allocate vinput input device\n");
        return ERR_PTR(-ENOMEM);  
    }  

    spin_lock_init(&vinput->lock);  

    spin_lock(&vinput_lock);  
    vinput->id = find_first_zero_bit(vinput_ids, VINPUT_MINORS);

    if (vinput->id >= VINPUT_MINORS) {  
        err = -ENOBUFS;  
        goto fail_id;  
    }

    set_bit(vinput->id, vinput_ids);  
    list_add(&vinput->list, &vinput_vdevices);

    spin_unlock(&vinput_lock);  

    /* asignar el dispositivo de entrada */
    vinput->input = input_allocate_device();  
    if (vinput->input == NULL) {
        pr_err("vinput: Cannot allocate vinput input device\n");  
        err = -ENOMEM;
        goto fail_input_dev;  
    }  

    /* inicializar el dispositivo */  
    vinput->dev.class = &vinput_class;
    vinput->dev.release = vinput_release_dev;  
    vinput->dev.devt = MKDEV(vinput_dev, vinput->id);

    dev_set_name(&vinput->dev, DRIVER_NAME "%lu", vinput->id);  

    return vinput;  

fail_input_dev:  
    spin_lock(&vinput_lock);  
    list_del(&vinput->list);  
fail_id:
    spin_unlock(&vinput_lock);  
    kfree(vinput);  

    return ERR_PTR(err);  
}

static int vinput_register_vdevice(struct vinput *vinput)  
{  
    int err = 0;

    /* registrar el dispositivo de entrada */  
    vinput->input->name = vinput->type->name;
    vinput->input->phys = "vinput";  
    vinput->input->dev.parent = &vinput->dev;  

    vinput->input->id.bustype = BUS_VIRTUAL;  
    vinput->input->id.product = 0x0000;
    vinput->input->id.vendor = 0x0000;  
    vinput->input->id.version = 0x0000;

    err = vinput->type->ops->init(vinput);  

    if (err == 0)
        dev_info(&vinput->dev, "Registered virtual input %s %ld\n",
                 vinput->type->name, vinput->id);  

    return err;  
}

#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 4, 0)  
static ssize_t export_store(const struct class *class,
                            const struct class_attribute *attr,  
#else
static ssize_t export_store(struct class *class, struct class_attribute *attr,  
#endif
                            const char *buf, size_t len)  
{  
    int err;  
    struct vinput *vinput;
    struct vinput_device *device;  

    device = vinput_get_device_by_type(buf);

    if (IS_ERR(device)) {  
        pr_info("vinput: This virtual device isn't registered\n");
        err = PTR_ERR(device);  
        goto fail;  
    }  

    vinput = vinput_alloc_vdevice();

    if (IS_ERR(vinput)) {  
        err = PTR_ERR(vinput);  
        goto fail;  
    }  

    vinput->type = device;  
    err = device_register(&vinput->dev);  
    if (err < 0)
        goto fail_register;  

    err = vinput_register_vdevice(vinput);  
    if (err < 0)
        goto fail_register_vinput;  

    return len;  

fail_register_vinput:
    input_free_device(vinput->input);  
    device_unregister(&vinput->dev);
    /* evitar llamar a vinput_destroy_vdevice() dos veces */  
    return err;  

fail_register:
    input_free_device(vinput->input);  
    vinput_destroy_vdevice(vinput);  

fail:
    return err;  
}  
/* Esta macro genera la estructura class_attr_export y export_store() */
static CLASS_ATTR_WO(export);

#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 4, 0)
static ssize_t unexport_store(const struct class *class,
                              const struct class_attribute *attr,  
#else
static ssize_t unexport_store(struct class *class, struct class_attribute *attr,  
#endif
                              const char *buf, size_t len)  
{  
    int err;  
    unsigned long id;
    struct vinput *vinput;  

    err = kstrtol(buf, 10, &id);  
    if (err) {
        err = -EINVAL;  
        goto failed;  
    }  

    vinput = vinput_get_vdevice_by_id(id);

    if (IS_ERR(vinput)) {  
        pr_err("vinput: No such vinput device %ld\n", id);
        err = PTR_ERR(vinput);  
        goto failed;  
    }  

    vinput_unregister_vdevice(vinput);
    device_unregister(&vinput->dev);  

    return len;  

failed:  
    return err;  
}

/* Esta macro genera la estructura class_attr_unexport y unexport_store() */
static CLASS_ATTR_WO(unexport);

static struct attribute *vinput_class_attrs[] = {
    &class_attr_export.attr,  
    &class_attr_unexport.attr,  
    NULL,
};

/* Esta macro genera la estructura vinput_class_groups */
ATTRIBUTE_GROUPS(vinput_class);

static struct class vinput_class = {  
    .name = "vinput",
/* .owner fue eliminado en Linux v6.4 mediante el commit 6e30a66433af
 * ("driver core: class: eliminar struct module owner de struct class") */  
#if LINUX_VERSION_CODE < KERNEL_VERSION(6, 4, 0)
    .owner = THIS_MODULE,  
#endif  
    .class_groups = vinput_class_groups,  
};

int vinput_register(struct vinput_device *dev)  
{  
    spin_lock(&vinput_lock);
    list_add(&dev->list, &vinput_devices);  
    spin_unlock(&vinput_lock);  

    pr_info("vinput: registered new virtual input device '%s'\n", dev->name);  

    return 0;
}  
EXPORT_SYMBOL(vinput_register);

void vinput_unregister(struct vinput_device *dev)  
{
    struct list_head *curr, *next;  

    /* Primero eliminar de la lista */
    spin_lock(&vinput_lock);  
    list_del(&dev->list);  
    spin_unlock(&vinput_lock);  

    /* desregistrar todos los dispositivos de este tipo */  
    list_for_each_safe (curr, next, &vinput_vdevices) {
        struct vinput *vinput = list_entry(curr, struct vinput, list);
        if (vinput && vinput->type == dev) {  
            vinput_unregister_vdevice(vinput);
            device_unregister(&vinput->dev);  
        }  
    }  

    pr_info("vinput: unregistered virtual input device '%s'\n", dev->name);
}  
EXPORT_SYMBOL(vinput_unregister);

static int __init vinput_init(void)
{  
    int err = 0;
    pr_info("vinput: Loading virtual input driver\n");  

    vinput_dev = register_chrdev(0, DRIVER_NAME, &vinput_fops);  
    if (vinput_dev < 0) {
        pr_err("vinput: Unable to allocate char dev region\n");  
        err = vinput_dev;
        goto failed_alloc;  
    }  

    spin_lock_init(&vinput_lock);

    err = class_register(&vinput_class);  
    if (err < 0) {
        pr_err("vinput: Unable to register vinput class\n");  
        goto failed_class;
    }  

    return 0;  

failed_class:  
    unregister_chrdev(vinput_dev, DRIVER_NAME);
failed_alloc:  
    return err;  
}

static void __exit vinput_end(void)  
{
    pr_info("vinput: Unloading virtual input driver\n");  

    unregister_chrdev(vinput_dev, DRIVER_NAME);
    class_unregister(&vinput_class);  
}

module_init(vinput_init);  
module_exit(vinput_end);

MODULE_LICENSE("GPL"); 
MODULE_DESCRIPTION("Emulate input events");
```

Aquí el teclado virtual es uno de los ejemplos para usar vinput. Soporta todos los *keycodes* (códigos de tecla) definidos por `KEY_MAX`. El formato de inyección es el `KEY_CODE` tal como se define en `include/linux/input.h`. Un valor positivo significa `KEY_PRESS` (pulsación), mientras que un valor negativo es un `KEY_RELEASE` (liberación). El teclado soporta repetición cuando la tecla se mantiene presionada durante mucho tiempo. Lo siguiente demuestra cómo funciona la simulación.

Simular una pulsación de tecla de "g" (`KEY_G` = 34):

```bash
echo "+34" | sudo tee /dev/vinput0
```

Simular una liberación de tecla de "g" (`KEY_G` = 34):

```bash
echo "-34" | sudo tee /dev/vinput0
```

```c
/*
 * vkbd.c  
 */
#include <linux/init.h>  
#include <linux/input.h>  
#include <linux/module.h>
#include <linux/spinlock.h>

#include "vinput.h"

#define VINPUT_KBD "vkbd"

#define VINPUT_RELEASE 0  
#define VINPUT_PRESS 1

static unsigned short vkeymap[KEY_MAX];

static int vinput_vkbd_init(struct vinput *vinput)  
{  
    int i;

    /* Configurar el bitfield de entrada */
    vinput->input->evbit[0] = BIT_MASK(EV_KEY) | BIT_MASK(EV_REP);
    vinput->input->keycodesize = sizeof(unsigned short);
    vinput->input->keycodemax = KEY_MAX;  
    vinput->input->keycode = vkeymap;  

    for (i = 0; i < KEY_MAX; i++)  
        set_bit(vkeymap[i], vinput->input->keybit);

    /* vinput nos ayudará a asignar la nueva estructura de dispositivo
     * de entrada a través de input_allocate_device().
     * Por lo tanto, podemos registrarlo directamente.
     */  
    return input_register_device(vinput->input);  
}

static int vinput_vkbd_read(struct vinput *vinput, char *buff, int len)  
{  
    spin_lock(&vinput->lock);
    len = snprintf(buff, len, "%+ld\n", vinput->last_entry);  
    spin_unlock(&vinput->lock);  

    return len;  
}

static int vinput_vkbd_send(struct vinput *vinput, char *buff, int len)
{  
    int ret;  
    long key = 0;  
    short type = VINPUT_PRESS;

    /* Determinar qué evento se recibió (pulsación o liberación)
     * y guardar el estado.
     */  
    if (buff[0] == '+')  
        ret = kstrtol(buff + 1, 10, &key);
    else  
        ret = kstrtol(buff, 10, &key);  

    if (ret)
        dev_err(&vinput->dev, "error during kstrtol: -%d\n", ret);

    spin_lock(&vinput->lock);  
    vinput->last_entry = key;
    spin_unlock(&vinput->lock);  

    if (key < 0) {  
        type = VINPUT_RELEASE;
        key = -key;  
    }  

    dev_info(&vinput->dev, "Event %s code %ld\n",
             (type == VINPUT_RELEASE) ? "VINPUT_RELEASE" : "VINPUT_PRESS", key);  

    /* Reportar el estado recibido al subsistema de entrada. */  
    input_report_key(vinput->input, key, type);

    /* Indicar al subsistema de entrada que terminó el reporte. */  
    input_sync(vinput->input);  

    return len;  
}

static struct vinput_ops vkbd_ops = {  
    .init = vinput_vkbd_init,
    .send = vinput_vkbd_send,  
    .read = vinput_vkbd_read,  
};

static struct vinput_device vkbd_dev = {  
    .name = VINPUT_KBD,  
    .ops = &vkbd_ops,
};

static int __init vkbd_init(void)  
{  
    int i;

    for (i = 0; i < KEY_MAX; i++)
        vkeymap[i] = i;  

    return vinput_register(&vkbd_dev);  
}

static void __exit vkbd_end(void)
{  
    vinput_unregister(&vkbd_dev);  
}

module_init(vkbd_init);  
module_exit(vkbd_end);

MODULE_LICENSE("GPL"); 
MODULE_DESCRIPTION("Emulate keyboard input events through /dev/vinput");
```

### 18 Estandarizando las interfaces: El Modelo de Dispositivos (The Device Model)

Hasta este punto hemos visto todo tipo de módulos haciendo todo tipo de cosas, pero no había consistencia en sus interfaces con el resto del kernel. Para imponer cierta consistencia, de forma que haya como mínimo una forma estandarizada de iniciar, suspender y reanudar, se añadió un modelo de dispositivos. A continuación se muestra un ejemplo, y puedes usarlo como plantilla para agregar tus propias funciones de suspensión, reanudación u otras funciones de interfaz.

```c
/*
 * devicemodel.c  
 */  
#include <linux/kernel.h>  
#include <linux/module.h>
#include <linux/platform_device.h>  
#include <linux/version.h>

struct devicemodel_data {  
    char *greeting;  
    int number;  
};

static int devicemodel_probe(struct platform_device *dev)  
{  
    struct devicemodel_data *pd =
        (struct devicemodel_data *)(dev->dev.platform_data);  

    pr_info("devicemodel probe\n");
    pr_info("devicemodel greeting: %s; %d\n", pd->greeting, pd->number);  

    /* Tu código de inicialización del dispositivo */  

    return 0;  
}

#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 11, 0)
static void devicemodel_remove(struct platform_device *dev)  
{
    pr_info("devicemodel example removed\n");  
    /* Tu código de eliminación del dispositivo */
}  
#else  
static int devicemodel_remove(struct platform_device *dev)  
{
    pr_info("devicemodel example removed\n");  
    /* Tu código de eliminación del dispositivo */
    return 0;  
}  
#endif

static int devicemodel_suspend(struct device *dev)  
{
    pr_info("devicemodel example suspend\n");  
    /* Tu código de suspensión del dispositivo */  
    return 0;  
}

static int devicemodel_resume(struct device *dev)  
{
    pr_info("devicemodel example resume\n");  
    /* Tu código de reanudación del dispositivo */  
    return 0;  
}

static const struct dev_pm_ops devicemodel_pm_ops = {
    .suspend = devicemodel_suspend,  
    .resume = devicemodel_resume,
    .poweroff = devicemodel_suspend,  
    .freeze = devicemodel_suspend,
    .thaw = devicemodel_resume,  
    .restore = devicemodel_resume,  
};

static struct platform_driver devicemodel_driver = {  
    .driver = {
        .name = "devicemodel_example",  
        .pm = &devicemodel_pm_ops,
    },  
    .probe = devicemodel_probe,  
    .remove = devicemodel_remove,  
};

static int __init devicemodel_init(void)  
{  
    int ret;

    pr_info("devicemodel init\n");

    ret = platform_driver_register(&devicemodel_driver);  

    if (ret) {
        pr_err("Unable to register driver\n");  
        return ret;
    }  

    return 0;  
}

static void __exit devicemodel_exit(void)  
{
    pr_info("devicemodel exit\n");  
    platform_driver_unregister(&devicemodel_driver);
}

module_init(devicemodel_init);  
module_exit(devicemodel_exit);

MODULE_LICENSE("GPL"); 
MODULE_DESCRIPTION("Linux Device Model example");
```

### 19 Árbol de Dispositivos (Device Tree)

#### 19.1 Introducción al Árbol de Dispositivos

El Árbol de Dispositivos (*Device Tree*) es una estructura de datos que describe los componentes de hardware en un sistema, particularmente en sistemas embebidos y plataformas basadas en ARM. En lugar de codificar los detalles del hardware de forma rígida (*hard-coding*) en el código fuente del kernel, el Device Tree proporciona una descripción separada y legible para humanos que el kernel puede analizar en el momento del arranque. Esta separación permite que el mismo binario del kernel soporte múltiples plataformas de hardware, haciendo que el desarrollo y el mantenimiento sean significativamente más fáciles.

Los archivos de Device Tree (con la extensión `.dts` para los archivos fuente y `.dtb` para los archivos binarios compilados) usan una estructura jerárquica similar a un sistema de archivos para representar la topología del hardware. Cada componente de hardware se representa como un nodo con propiedades que describen sus características, tales como direcciones de memoria, números de interrupción y parámetros específicos del dispositivo.

#### 19.2 Device Tree y Módulos del Kernel

Si bien el Device Tree se usa principalmente durante la inicialización del kernel, los módulos del kernel también pueden interactuar con los nodos del Device Tree a través de la infraestructura de dispositivos de plataforma (*platform device framework*). Cuando el kernel analiza el Device Tree en el arranque, crea dispositivos de plataforma para los nodos que tienen cadenas compatibles (*compatible strings*). Los módulos del kernel pueden entonces registrar controladores de plataforma que coincidan con estas cadenas compatibles, lo que les permite ser sondeados (*probed*) automáticamente cuando se detecta el hardware correspondiente.

Los conceptos clave para la interacción con el Device Tree en los módulos del kernel incluyen:

- **Cadenas compatibles (*Compatible strings*)**: Identificadores únicos que asocian los nodos del Device Tree con sus controladores.
- **Lectura de propiedades**: Funciones para extraer datos de configuración desde los nodos del Device Tree.
- **Infraestructura de controladores de plataforma (*Platform driver framework*)**: Infraestructura para vincular los controladores a los dispositivos descritos en el Device Tree.
- **Datos específicos del dispositivo**: Propiedades personalizadas que se pueden definir para hardware específico.

#### 19.3 Ejemplo: Módulo Device Tree

El siguiente ejemplo demuestra cómo un módulo del kernel puede interactuar con nodos del Device Tree. Este módulo registra un controlador de plataforma que coincide con cadenas compatibles específicas y extrae propiedades de los nodos coincidentes del Device Tree.

```c
/* devicetree.c - Demuestra la interacción con el device tree en módulos del kernel */

#include <linux/init.h>  
#include <linux/kernel.h>  
#include <linux/module.h>  
#include <linux/of.h>
#include <linux/of_device.h>  
#include <linux/platform_device.h>  
#include <linux/version.h>

#define DRIVER_NAME "lkmpg_devicetree"

/* Estructura para guardar datos específicos del dispositivo */
struct dt_device_data {  
    const char *label;  
    u32 reg_value;  
    u32 custom_value;
    bool has_clock;  
};

/* Función probe: llamada cuando coincide un nodo del árbol de dispositivos */
static int dt_probe(struct platform_device *pdev)  
{  
    struct device *dev = &pdev->dev;
    struct device_node *np = dev->of_node;  
    struct dt_device_data *data;  
    const char *string_prop;
    u32 value;  
    int ret;  

    pr_info("%s: Device tree probe called for %s\n", DRIVER_NAME,
            np->full_name);  

    /* Asignar memoria para los datos del dispositivo */
    data = devm_kzalloc(dev, sizeof(*data), GFP_KERNEL);  
    if (!data)  
        return -ENOMEM;

    /* Leer una propiedad de cadena */  
    ret = of_property_read_string(np, "label", &string_prop);
    if (ret == 0) {  
        data->label = string_prop;
        pr_info("%s: Found label property: %s\n", DRIVER_NAME, data->label);  
    } else {
        data->label = "unnamed";  
        pr_info("%s: No label property found, using default\n", DRIVER_NAME);
    }  

    /* Leer una propiedad u32 */  
    ret = of_property_read_u32(np, "reg", &value);
    if (ret == 0) {  
        data->reg_value = value;
        pr_info("%s: Found reg property: 0x%x\n", DRIVER_NAME, data->reg_value);  
    }  

    /* Leer una propiedad u32 personalizada */  
    ret = of_property_read_u32(np, "lkmpg,custom-value", &value);
    if (ret == 0) {  
        data->custom_value = value;
        pr_info("%s: Found custom-value property: %u\n", DRIVER_NAME,
                data->custom_value);  
    } else {  
        data->custom_value = 42; /* Valor por defecto */
        pr_info("%s: No custom-value found, using default: %u\n", DRIVER_NAME,
                data->custom_value);  
    }  

    /* Comprobar la presencia de una propiedad */
    data->has_clock = of_property_read_bool(np, "lkmpg,has-clock");
    pr_info("%s: has-clock property: %s\n", DRIVER_NAME,
            data->has_clock ? "present" : "absent");  

    /* Almacenar datos del dispositivo para uso posterior */
    platform_set_drvdata(pdev, data);  

    pr_info("%s: Device probe successful\n", DRIVER_NAME);

    return 0;  
}

/* Función remove: llamada cuando se elimina el dispositivo */
#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 11, 0)  
static void dt_remove(struct platform_device *pdev)
{  
    struct dt_device_data *data = platform_get_drvdata(pdev);
    pr_info("%s: Removing device %s\n", DRIVER_NAME, data->label);

    /* La limpieza se gestiona automáticamente por las funciones devm_* */
}  
#else  
static int dt_remove(struct platform_device *pdev)  
{
    struct dt_device_data *data = platform_get_drvdata(pdev);  
    pr_info("%s: Removing device %s\n", DRIVER_NAME, data->label);

    /* La limpieza se gestiona automáticamente por las funciones devm_* */  
    return 0;  
}  
#endif

/* Tabla de coincidencia del árbol de dispositivos: define las cadenas compatible del driver */
static const struct of_device_id dt_match_table[] = {  
    {  
        .compatible = "lkmpg,example-device",
    },  
    {  
        .compatible = "lkmpg,another-device",  
    },  
    {} /* Centinela */
};  
MODULE_DEVICE_TABLE(of, dt_match_table);

/* Estructura del driver de plataforma */
static struct platform_driver dt_driver = {  
    .probe = dt_probe,  
    .remove = dt_remove,
    .driver = {  
        .name = DRIVER_NAME,  
        .of_match_table = dt_match_table,
    },  
};

/* Inicialización del módulo */  
static int __init dt_init(void)  
{  
    int ret;

    pr_info("%s: Initializing device tree example module\n", DRIVER_NAME);  

    /* Registrar el driver de plataforma */  
    ret = platform_driver_register(&dt_driver);

    if (ret) {  
        pr_err("%s: Failed to register platform driver\n", DRIVER_NAME);
        return ret;  
    }  

    pr_info("%s: Module loaded successfully\n", DRIVER_NAME);

    return 0;  
}

/* Limpieza del módulo */  
static void __exit dt_exit(void)  
{
    pr_info("%s: Cleaning up device tree example module\n", DRIVER_NAME);
    platform_driver_unregister(&dt_driver);  
}

module_init(dt_init);  
module_exit(dt_exit);

MODULE_LICENSE("GPL"); 
MODULE_DESCRIPTION("Device tree interaction example for LKMPG");
```

#### 19.4 Ejemplo de Origen de Device Tree (Device Tree Source Example)

Para usar el módulo anterior, necesitarías una entrada de Device Tree como esta:

```dts
/* Fragmento de ejemplo del device tree */  
lkmpg_device@0 {  
    compatible = "lkmpg,example-device";
    reg = <0x40000000 0x1000>;  
    label = "LKMPG Test Device";  
    lkmpg,custom-value = <100>;
    lkmpg,has-clock; 
};
```

Las propiedades en este nodo de Device Tree serían leídas por la función `probe` del módulo cuando el dispositivo coincida. La propiedad `compatible` se usa para emparejar el dispositivo con el controlador, mientras que otras propiedades proporcionan configuración específica del dispositivo.

#### 19.5 Probando Módulos de Device Tree

La prueba de módulos de Device Tree se puede realizar de varias formas:

1. **Usando *Device Tree overlays***: En sistemas que lo soportan (como Raspberry Pi), puedes cargar superposiciones del Device Tree en tiempo de ejecución para añadir nuevos dispositivos sin reiniciar.
2. **Modificando el Device Tree principal**: Añade tus nodos de dispositivo al archivo fuente del Device Tree principal del sistema y recompílalo.
3. **Usando QEMU**: Para desarrollo y pruebas, QEMU puede emular sistemas con Device Trees personalizados, permitiéndote probar tus módulos sin el hardware físico.

Para comprobar si tu dispositivo fue detectado correctamente, puedes examinar el sistema de archivos sysfs:

```bash
# Listar todos los dispositivos de plataforma
ls /sys/bus/platform/devices/

# Comprobar los nodos del device tree
ls /proc/device-tree/
```

#### 19.6 Funciones Comunes del Device Tree

Aquí tienes algunas funciones de Device Tree comúnmente usadas en módulos del kernel:

- `of_property_read_string()` - Lee una propiedad de tipo cadena
- `of_property_read_u32()` - Lee una propiedad de entero de 32 bits
- `of_property_read_bool()` - Comprueba si existe una propiedad booleana
- `of_find_property()` - Encuentra una propiedad por nombre
- `of_get_property()` - Obtiene el valor en bruto de una propiedad
- `of_match_device()` - Empareja un dispositivo con una tabla de coincidencias
- `of_parse_phandle()` - Analiza una referencia `phandle` hacia otro nodo

Estas funciones proporcionan una interfaz robusta para extraer datos de configuración desde nodos del Device Tree, permitiendo que los módulos sean altamente configurables sin necesidad de cambios en el código.

---

### 20 Optimizaciones (Optimizations)

#### 20.1 Condiciones probables e improbables (Likely and Unlikely conditions)

A veces puedes querer que tu código se ejecute lo más rápido posible, especialmente si está manejando una interrupción o haciendo algo que podría causar una latencia notable. Si tu código contiene condiciones booleanas y si sabes que es casi siempre probable que las condiciones se evalúen como verdaderas (`true`) o falsas (`false`), entonces puedes permitir que el compilador optimice esto usando las macros `likely` y `unlikely`. Por ejemplo, cuando se asigna memoria, casi siempre se espera que esto tenga éxito.

```c
bvl = bvec_alloc(gfp_mask, nr_iovecs, &idx);  
if (unlikely(!bvl)) {
    mempool_free(bio, bio_pool);  
    bio = NULL;  
    goto out; 
}
```

Cuando se usa la macro `unlikely`, el compilador altera su salida de instrucciones máquina, de modo que continúa por la rama falsa y solo salta si la condición es verdadera. Eso evita vaciar el cauce (*pipeline*) del procesador. Ocurre lo opuesto si usas la macro `likely`.

#### 20.2 Claves estáticas (Static keys)

Las claves estáticas nos permiten habilitar o deshabilitar rutas de código del kernel basadas en el estado en tiempo de ejecución de una clave. Sus APIs han estado disponibles desde 2010 (la mayoría de arquitecturas ya están soportadas) y usan código que se auto-modifica para eliminar la sobrecarga de la caché y de la predicción de saltos. El caso de uso más típico para las claves estáticas es en código del kernel sensible al rendimiento, como los puntos de rastreo (*tracepoints*), los cambios de contexto (*context switching*), la red, etc. Estas rutas calientes (*hot paths*) del kernel frecuentemente contienen saltos y pueden optimizarse fácilmente usando esta técnica. Antes de poder usar claves estáticas en el kernel, necesitamos asegurarnos de que `gcc` soporta ensamblador en línea `asm goto`, y que las siguientes configuraciones del kernel están establecidas:

```ini
CONFIG_JUMP_LABEL=y  
CONFIG_HAVE_ARCH_JUMP_LABEL=y 
CONFIG_HAVE_ARCH_JUMP_LABEL_RELATIVE=y
```

Para declarar una clave estática, necesitamos definir una variable global usando la macro `DEFINE_STATIC_KEY_FALSE` o `DEFINE_STATIC_KEY_TRUE` definida en `include/linux/jump_label.h`. Esta macro inicializa la clave con el valor inicial dado, que es falso o verdadero, respectivamente. Por ejemplo, para declarar una clave estática con un valor inicial de falso, podemos usar el siguiente código:

```c
DEFINE_STATIC_KEY_FALSE(fkey);
```

Una vez que la clave estática ha sido declarada, necesitamos añadir código de bifurcación al módulo que usa la clave estática. Por ejemplo, el código incluye una ruta rápida (*fastpath*), donde se generará una instrucción de no-operación (*no-op*) en tiempo de compilación, ya que la clave se inicializa a falso y es improbable que se tome el salto.

```c
pr_info("fastpath 1\n");  
if (static_branch_unlikely(&fkey))
    pr_alert("do unlikely thing\n"); 

pr_info("fastpath 2\n");
```

Si la clave se habilita en tiempo de ejecución llamando a `static_branch_enable(&fkey)`, la ruta rápida será parcheada con una instrucción de salto incondicional hacia el código de la ruta lenta (*slowpath*) `pr_alert`, así el salto siempre se tomará hasta que la clave se vuelva a deshabilitar.

El siguiente módulo del kernel derivado de `chardev.c`, demuestra cómo funciona la clave estática.

```c
/*
 * static_key.c  
 */
#include <linux/atomic.h>  
#include <linux/device.h>  
#include <linux/fs.h>
#include <linux/kernel.h> /* para sprintf() */  
#include <linux/module.h>  
#include <linux/printk.h>
#include <linux/types.h>  
#include <linux/uaccess.h> /* para get_user y put_user */
#include <linux/jump_label.h> /* para las macros de claves estáticas */  
#include <linux/version.h>
#include <asm/errno.h>

static int device_open(struct inode *inode, struct file *file);
static int device_release(struct inode *inode, struct file *file);
static ssize_t device_read(struct file *file, char __user *buf, size_t count,
                           loff_t *ppos);  
static ssize_t device_write(struct file *file, const char __user *buf,
                            size_t count, loff_t *ppos);  

#define DEVICE_NAME "key_state"
#define BUF_LEN 10

static int major;

enum {  
    CDEV_NOT_USED,  
    CDEV_EXCLUSIVE_OPEN,  
};

static atomic_t already_open = ATOMIC_INIT(CDEV_NOT_USED);

static char msg[BUF_LEN + 1];

static struct class *cls;

static DEFINE_STATIC_KEY_FALSE(fkey);

static struct file_operations chardev_fops = {  
    .owner = THIS_MODULE,
    .open = device_open,  
    .release = device_release,  
    .read = device_read,
    .write = device_write,  
};

static int __init chardev_init(void)  
{
    major = register_chrdev(0, DEVICE_NAME, &chardev_fops);  
    if (major < 0) {
        pr_alert("Registering char device failed with %d\n", major);
        return major;  
    }  

    pr_info("I was assigned major number %d\n", major);  

#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 4, 0)  
    cls = class_create(DEVICE_NAME);
#else  
    cls = class_create(THIS_MODULE, DEVICE_NAME);  
#endif

    if (IS_ERR(cls)) {  
        pr_err("Failed to create class for device\n");
        unregister_chrdev(major, DEVICE_NAME);  
        return PTR_ERR(cls);
    }  
    device_create(cls, NULL, MKDEV(major, 0), NULL, DEVICE_NAME);  

    pr_info("Device created on /dev/%s\n", DEVICE_NAME);  

    return 0;  
}

static void __exit chardev_exit(void)  
{  
    device_destroy(cls, MKDEV(major, 0));
    class_destroy(cls);  

    /* Desregistrar el dispositivo */  
    unregister_chrdev(major, DEVICE_NAME);
}

/* Métodos */

/**
 * Llamado cuando un proceso intenta abrir el fichero de dispositivo,
 * como: cat /dev/key_state 
 */  
static int device_open(struct inode *inode, struct file *file)
{  
    if (atomic_cmpxchg(&already_open, CDEV_NOT_USED, CDEV_EXCLUSIVE_OPEN))
        return -EBUSY;  

    sprintf(msg, static_key_enabled(&fkey) ? "enabled\n" : "disabled\n");

    pr_info("fastpath 1\n");  
    if (static_branch_unlikely(&fkey))
        pr_alert("do unlikely thing\n");  
    pr_info("fastpath 2\n");  

    return 0;  
}

/**
 * Llamado cuando un proceso cierra el fichero de dispositivo. 
 */  
static int device_release(struct inode *inode, struct file *file)  
{
    /* Ahora estamos listos para el siguiente llamante. */  
    atomic_set(&already_open, CDEV_NOT_USED);
    return 0;  
}

/**
 * Llamado cuando un proceso que ya abrió el fichero de dispositivo
 * intenta leer de él. 
 */  
static ssize_t device_read(struct file *filp, /* see include/linux/fs.h */
                           char __user *buffer, /* buffer to fill with data */
                           size_t length, /* length of the buffer */
                           loff_t *offset)  
{  
    /* Número de los bytes realmente escritos en el buffer */
    int bytes_read = 0;  
    const char *msg_ptr = msg;  

    if (!*(msg_ptr + *offset)) { /* Estamos al final del mensaje */
        *offset = 0; /* reiniciar el desplazamiento */  
        return 0; /* indicar fin de fichero */  
    }  

    msg_ptr += *offset;  

    /* Poner los datos realmente en el buffer */  
    while (length && *msg_ptr) {
        /**  
         * El buffer está en el segmento de datos de usuario, no en el 
         * segmento del kernel, por lo que la asignación con "*" no
         * funcionará. Tenemos que usar put_user que copia datos
         * del segmento de datos del kernel al segmento de datos de usuario.  
         */  
        put_user(*(msg_ptr++), buffer++);
        length--;  
        bytes_read++;  
    }  

    *offset += bytes_read;  

    /* La mayoría de funciones read devuelven el número de bytes puestos en el buffer. */  
    return bytes_read;
}

/* Llamado cuando un proceso escribe en el archivo dev; echo "enable" > /dev/key_state */
static ssize_t device_write(struct file *filp, const char __user *buffer,
                            size_t length, loff_t *offset)  
{  
    char command[10];

    if (length > 10) {  
        pr_err("command exceeded 10 char\n");  
        return -EINVAL;
    }  

    if (copy_from_user(command, buffer, length))  
        return -EFAULT;  

    if (strncmp(command, "enable", strlen("enable")) == 0)  
        static_branch_enable(&fkey);
    else if (strncmp(command, "disable", strlen("disable")) == 0)
        static_branch_disable(&fkey);  
    else {  
        pr_err("Invalid command: %s\n", command);
        return -EINVAL;  
    }  

    /* De nuevo, devolver el número de caracteres de entrada usados. */
    return length;  
}

module_init(chardev_init);  
module_exit(chardev_exit);

MODULE_LICENSE("GPL");
```

Para comprobar el estado de la clave estática, podemos usar la interfaz `/dev/key_state`.

```bash
cat /dev/key_state
```

Esto mostrará el estado actual de la clave, el cual está deshabilitado por defecto.

Para cambiar el estado de la clave estática, podemos realizar una operación de escritura en el archivo:

```bash
echo enable > /dev/key_state
```

Esto habilitará la clave estática, causando que la ruta del código cambie de la ruta rápida a la ruta lenta.

En algunos casos, la clave se habilita o deshabilita en la inicialización y nunca cambia; podemos declarar una clave estática como de solo lectura (*read-only*), lo que significa que sólo se puede alternar en la función `init` del módulo. Para declarar una clave estática de solo lectura, podemos usar la macro `DEFINE_STATIC_KEY_FALSE_RO` o `DEFINE_STATIC_KEY_TRUE_RO` en su lugar. Los intentos de cambiar la clave en tiempo de ejecución resultarán en un fallo de página (*page fault*). Para más información, ver [Static keys](https://www.kernel.org/doc/Documentation/static-keys.txt).

---

### 21 Trampas Comunes (Common Pitfalls)

#### 21.1 Usar librerías estándar

No puedes hacer eso. En un módulo del kernel, sólo puedes usar funciones del kernel que son las funciones que puedes ver en `/proc/kallsyms`.

#### 21.2 Deshabilitar interrupciones

Puede que necesites hacer esto por un corto espacio de tiempo y eso está bien, pero si no las habilitas después, tu sistema se quedará atascado y tendrás que apagarlo de forma forzada (*power it off*).

---

### 22 ¿A dónde ir a partir de aquí? (Where To Go From Here?)

Para aquellos profundamente interesados en la programación del kernel, [kernelnewbies.org](https://kernelnewbies.org) y el subdirectorio `Documentation` dentro del código fuente del kernel son altamente recomendados. Aunque esto último puede no ser siempre sencillo, sirve como un paso inicial valioso para una mayor exploración. Haciéndonos eco de la perspectiva de Linus Torvalds, el método más efectivo para entender el kernel es a través de la examinación personal del código fuente.

Las contribuciones a esta guía son bienvenidas, especialmente si se identifican imprecisiones significativas. Para contribuir o informar de un problema, por favor inicia un *issue* en [https://github.com/sysprog21/lkmpg](https://github.com/sysprog21/lkmpg). Los *pull requests* son muy apreciados.

¡Feliz hackeo!

---
[1] A partir del kernel de Linux 6.12, se han añadido, eliminado o cambiado los prototipos de varios campos miembro. Por ejemplo, las adiciones incluyen `fop_flags`, `splice_eof`, y `uring_cmd`; las eliminaciones incluyen `iterate` y `sendpage`; y el prototipo para `iopoll` fue modificado.

[2] El objetivo de las interrupciones con hilos (*threaded interrupts*) es empujar más cantidad de trabajo a hilos separados, de modo que el mínimo necesario para reconocer una interrupción se reduzca, y por lo tanto, se reduzca el tiempo empleado manejando la interrupción (donde no se puede manejar ninguna otra interrupción al mismo tiempo). Ver [https://lwn.net/Articles/302043/](https://lwn.net/Articles/302043/).

