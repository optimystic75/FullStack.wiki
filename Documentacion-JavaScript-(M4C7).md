## DOCUMENTACION JAVASCRIPT 



### ¿Qué diferencia a Javascript de cualquier otro lenguaje de programación?

JavaScript se diferencia de otros lenguajes de programación en varios aspectos:

#### <u>Tiene una sintaxis de estilo C</u>

La sintaxis estilo C es un estilo de programación y escritura de código que se basa en el lenguaje de programación C y que ha influido en muchos otros lenguajes modernos. Es conocido por su uso de llaves (`{}`) para agrupar bloques de código, y su uso de puntos y comas (`;`) para finalizar las sentencias. 

`Características clave de la sintaxis estilo C incluyen:`

1. **Variables y tipos de datos**: Los lenguajes con sintaxis estilo C suelen tener un sistema de tipos estáticos y declarar variables con sus tipos, como `int`, `float`, `char`, etc.

2. **Estructuras de control**: Usan estructuras de control como `if-else`, `for`, `while`, `switch`, etc. que suelen estar encerradas en llaves (`{}`).

3. **Operadores**: Los lenguajes estilo C usan operadores aritméticos, de comparación y lógicos comunes como `+`, `-`, `*`, `/`, `==`, `!=`, `&&`, `||`, etc.

4. **Comentarios**: Permiten comentarios de línea única (`//`) o bloques de comentarios (`/* */`).

5. **Funciones**: Las funciones se definen especificando su tipo de retorno, nombre y parámetros, y el cuerpo de la función se encierra en llaves (`{}`).

6. **Punteros**: C (y los lenguajes derivados de él, como C++ o Java) permiten el uso de punteros para manejar direcciones de memoria.



#### <u>Admite escritura dinámica</u>

La escritura dinámica en programación se refiere a la capacidad de cambiar la estructura o el comportamiento de un programa mientras se está ejecutando. En un lenguaje de programación, la escritura dinámica puede implicar:

1. **Cambio de Tipos de Variables**: En algunos lenguajes como Python, puedes cambiar el tipo de una variable en cualquier momento durante la ejecución del programa. Por ejemplo, una variable puede contener un número en un momento y una cadena de texto en otro.

2. **Creación de Nuevas Clases o Métodos**: En lenguajes como Python, puedes definir nuevas clases o métodos en tiempo de ejecución. Por ejemplo, puedes usar `type` para crear una nueva clase.

3. **Modificación de Clases o Métodos Existentes**: Puedes agregar métodos a una clase o modificar su comportamiento mientras el programa se está ejecutando.

4. **Reflexión**: Muchos lenguajes, como Python o Java, permiten inspeccionar y modificar objetos, clases y métodos en tiempo de ejecución mediante técnicas de reflexión.

5. **Evaluación de Código en Tiempo de Ejecución**: Lenguajes como Python permiten evaluar expresiones o ejecutar código desde una cadena de texto utilizando `eval()` o `exec()`.

La escritura dinámica puede aumentar la flexibilidad y potencia de un programa, pero también puede introducir complejidad y hacer que el código sea más difícil de entender y depurar. Por lo tanto, debe utilizarse con cuidado y cuando sea realmente necesario para aprovechar sus ventajas.



#### <u>Sigue programación asincrónica basada en eventos</u>

La **programación asincrónica** basada en eventos es un paradigma de programación que se utiliza para manejar tareas que pueden llevar tiempo o ser bloqueantes, de manera que el flujo de ejecución de un programa no se detenga mientras espera a que estas tareas se completen. En lugar de seguir un flujo de ejecución lineal, este tipo de programación permite que el programa reaccione a eventos que ocurren durante la ejecución.

`A continuación, algunos conceptos clave de la programación asincrónica basada en eventos:`

1. **Eventos**: Son señales de que algo ha ocurrido. Por ejemplo, un evento puede ser que un archivo ha sido leído o que se ha recibido una respuesta de una solicitud de red.

2. **Manejadores de eventos**: Son funciones que se ejecutan en respuesta a un evento específico. Por ejemplo, puedes tener un manejador de evento que se active cuando se recibe un clic de un usuario en una interfaz gráfica.

3. **Bucle de eventos**: Es un componente central de la programación basada en eventos. Es un ciclo que está constantemente revisando si hay eventos pendientes y, si los hay, invoca los manejadores de eventos correspondientes.

4. **Programación asincrónica**: En programación asincrónica, las tareas de larga duración (como leer un archivo grande o esperar una respuesta de red) se delegan a un hilo o proceso separado, y cuando esa tarea finaliza, se dispara un evento para indicar que la tarea está completa.

5. **Promesas/Futuros**: En muchos lenguajes modernos (como JavaScript, Python o C#), las promesas (también conocidas como futuros) son objetos que representan tareas asincrónicas. Permiten manejar resultados y errores de manera elegante y encadenar tareas asincrónicas.

6. **Callback**: Es una función que se pasa como argumento a otra función y se invoca cuando la tarea asincrónica se completa. Aunque este enfoque es común, puede llevar a un problema conocido como "callback hell" si se encadenan muchas llamadas de retorno.

Un ejemplo de programación asincrónica basada en eventos puede ser un servidor web que espera solicitudes entrantes. Cada vez que se recibe una solicitud, se dispara un evento, y un manejador de eventos procesa la solicitud y envía una respuesta.

En general, la programación asincrónica basada en eventos es muy útil en entornos donde hay muchas tareas de I/O o de red que pueden bloquear el flujo de ejecución si se hacen de forma sincrónica.



#### <u>Reduce la carga en el servidor</u>

El lenguaje se ejecuta en el lado del cliente en lugar del servidor. Por lo tanto, el servidor no tiene que lidiar con el estrés de ejecutar JavaScript. Una vez que se reduzca esta carga, el servidor funcionará más rápidamente y se concentrará en otras tareas como la gestión de datos.



#### <u>Es interpretado directamente por los navegadores web</u>

A diferencia de los lenguajes compilados (aquellos que se transforman de un código fuente legible por humanos a un código de máquina ejecutable por la computadora antes de la ejecución), **JavaScript** es interpretado directamente por los navegadores web, lo que permite un desarrollo rápido sin necesidad de pasos de compilación.

JavaScript es un lenguaje de programación relativamente ligero que se parece al lenguaje humano. Como lenguaje de programación orientado a objetos, JavaScript está diseñado para hacer que el desarrollo web sea más: **interactivo y dinámico**, permitiendo a los desarrolladores crear interfaces ricas y aplicaciones web complejas.

