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





### ¿Cuáles son algunos tipos de datos JS?

En JavaScript, existen varios tipos de datos que se pueden clasificar en dos categorías principales: `tipos de datos primitivos` y `tipos de datos de referencia`.

#### Tipos de datos primitivos

1. **Number**: Representa valores numéricos, ya sean enteros o decimales. Por ejemplo: `42` o `3.14`

   ```javascript
   let entero = 42;
   let decimal = 3.14;
   ```

2. **String**: Representa cadenas de texto. Por ejemplo: `"Hola, mundo"`.

   ```javascript
   let saludo = "Hola, mundo";
   ```

3. **Boolean**: Representa valores booleanos, es decir, `true` o `false`.

   ```javascript
   let esVerdadero = true;
   let esFalso = false;
   ```

4. **Null**: Representa un valor nulo, es decir, la ausencia de un valor.

   ```javascript
   let valorNulo = null;
   ```

5. **Undefined**: Representa una variable que ha sido declarada pero no tiene un valor asignado.

   ```javascript
   let noDefinido;
   console.log(noDefinido); // undefined porque no se ha asignado ningún valor
   ```

6. **BigInt**: Permite trabajar con enteros muy grandes, que no cabrían en un número convencional. Se representa añadiendo una `n` al final del número, por ejemplo: `9007199254740991n`.

   ```javascript
   let numeroGrande = 9007199254740991n; // Debe terminar con 'n' para ser un BigInt
   ```

7. **Symbol**: Representa un valor único y primitivo, que se utiliza principalmente como clave en objetos para evitar colisiones con otras claves.

   ```javascript
   let simbolo = Symbol('claveUnica');
   let objeto = {
       [simbolo]: "Valor asociado al símbolo"
   };
   ```

#### Tipos de datos de referencia

1. **Object**: Es el tipo de datos más general en JavaScript y se utiliza para representar objetos, ya sean objetos literales, matrices, funciones, o instancias de clases.

   ```javascript
   let persona = {
       nombre: "Juan",
       edad: 30,
       saludo: function() {
           return "Hola, soy " + this.nombre;
       }
   };
   ```

2. **Array**: Es un tipo especial de objeto que se utiliza para almacenar colecciones ordenadas de elementos.

   ```javascript
   let colores = ["rojo", "verde", "azul"];
   ```

3. **Function**: Es un tipo especial de objeto que representa una función o método.

   ```javascript
   function sumar(a, b) {
       return a + b;
   }
   ```

4. **Date**: Representa fechas y horas, y ofrece métodos para manipular datos relacionados con el tiempo.

   ```javascript
   let fecha = new Date();
   console.log(fecha); // Imprime la fecha y hora actual
   ```

5. **RegExp**: Representa una expresión regular, que se utiliza para realizar búsquedas de patrones en cadenas de texto.

   ```javascript
   let patron = /hola/;
   let texto = "Hola, ¿cómo estás?";
   console.log(patron.test(texto)); // true porque el patrón 'hola' está en el texto
   ```

Estos son los tipos de datos más comunes que se encuentran en JavaScript. Además, puedes definir tus propios tipos de datos utilizando objetos o clases.

Estos ejemplos muestran cómo puedes usar y trabajar con diferentes tipos de datos en JavaScript. 



### ¿Cuáles son las tres funciones de String en JS?

JavaScript proporciona una variedad de métodos para manipular cadenas (strings). Aquí hay tres funciones comunes de la clase `String`:

1. **`String.prototype.toUpperCase()`**:

   - Convierte una cadena a mayúsculas.

   - Ejemplo:

     ```javascript
     let str = "hola";
     let upperStr = str.toUpperCase(); // "HOLA"
     ```

2. **`String.prototype.includes()`**:

   - Determina si una cadena contiene un valor específico.

   - Devuelve `true` si la cadena contiene el valor, de lo contrario `false`.

   - Ejemplo:

     ```javascript
     let str = "Hola mundo";
     let contains = str.includes("mundo"); // true
     ```

3. **`String.prototype.replace()`**:

   - Reemplaza una parte de una cadena con otra cadena.

   - Acepta dos argumentos: el valor que se desea reemplazar y el nuevo valor.

   - Ejemplo:

     ```javascript
     let str = "Hola mundo";
     let newStr = str.replace("mundo", "chats"); // "Hola chats"
     ```

Estas son solo tres de las muchas funciones de la clase `String` en JavaScript. Hay muchas otras funciones útiles para manipular cadenas, como `substring`, `charAt`, `split`, etc.



Aquí tienes más ejemplos de métodos de la clase `String` en JavaScript:

4. **`String.prototype.substring()`**:

   - Devuelve una parte de la cadena entre los índices especificados.

   - Ejemplo:

     ```javascript
     let str = "Hola mundo";
     let subStr = str.substring(5, 10); // "mundo"
     ```

5. **`String.prototype.charAt()`**:

   - Devuelve el carácter en el índice especificado.

   - Ejemplo:

     ```javascript
     let str = "Hola";
     let char = str.charAt(1); // "o"
     ```

6. **`String.prototype.indexOf()`**:

   - Devuelve el índice de la primera aparición de un valor especificado.

   - Devuelve `-1` si el valor no se encuentra en la cadena.

   - Ejemplo:

     ```javascript
     let str = "Hola mundo";
     let index = str.indexOf("mundo"); // 5
     ```

7. **`String.prototype.split()`**:

   - Divide una cadena en un array de subcadenas usando un delimitador específico.

   - Ejemplo:

     ```javascript
     let str = "Hola mundo";
     let words = str.split(" "); // ["Hola", "mundo"]
     ```

8. **`String.prototype.trim()`**:

   - Elimina los espacios en blanco al inicio y al final de una cadena.

   - Ejemplo:

     ```javascript
     let str = "  Hola mundo  ";
     let trimmedStr = str.trim(); // "Hola mundo"
     ```

9. **`String.prototype.repeat()`**:

   - Devuelve una nueva cadena que consiste en la original repetida el número de veces especificado.

   - Ejemplo:

     ```javascript
     let str = "Hola";
     let repeatedStr = str.repeat(3); // "HolaHolaHola"
     ```

10. **`String.prototype.startsWith()`**:

    - Verifica si una cadena comienza con un valor especificado.

    - Devuelve `true` si la cadena comienza con el valor, de lo contrario `false`.

    - Ejemplo:

      ```javascript
      let str = "Hola mundo";
      let startsWith = str.startsWith("Hola"); // true
      ```

Estos son solo algunos de los métodos de la clase `String` en JavaScript que puedes utilizar para manipular y trabajar con cadenas.



### ¿Qué es un condicional?

En JavaScript, un condicional es una estructura de control de flujo que permite ejecutar diferentes bloques de código en función de una condición determinada. Los condicionales se utilizan para tomar decisiones en el código basándose en si una condición es verdadera o falsa.

La estructura más común para un condicional en JavaScript es la declaración `if...else`. Aquí tienes un ejemplo básico de cómo se usa:

```javascript
let numero = 5;

if (numero > 0) {
    console.log("El número es positivo");
} else {
    console.log("El número no es positivo");
}
```

En este ejemplo, la condición `numero > 0` se evalúa. Si la condición es verdadera (es decir, el número es mayor que cero), se ejecuta el bloque de código dentro de las llaves después de `if`. Si la condición es falsa, se ejecuta el bloque de código dentro de las llaves después de `else`.

También se puede usar `else if` para evaluar múltiples condiciones:

```javascript
let numero = 5;

if (numero > 0) {
    console.log("El número es positivo");
} else if (numero < 0) {
    console.log("El número es negativo");
} else {
    console.log("El número es cero");
}
```

Además de `if...else`, otra estructura de condicionales en JavaScript es la declaración `switch`, que se usa para comparar un valor con múltiples casos y ejecutar el bloque de código correspondiente si hay coincidencia:

```javascript
let color = "rojo";

switch (color) {
    case "rojo":
        console.log("El color es rojo");
        break;
    case "verde":
        console.log("El color es verde");
        break;
    case "azul":
        console.log("El color es azul");
        break;
    default:
        console.log("Color desconocido");
}
```

En este ejemplo, el valor de `color` se compara con los casos especificados, y el bloque de código correspondiente se ejecuta según el valor de `color`. Si no hay coincidencia, se ejecuta el bloque `default`.



Aquí tienes algunos ejemplos adicionales de estructuras condicionales en JavaScript:

#### Ejemplo con múltiples condiciones `if...else if...else`:

Este ejemplo muestra cómo se pueden encadenar varias condiciones `if...else if` para manejar diferentes situaciones:

```javascript
let temperatura = 20;

if (temperatura > 30) {
    console.log("Hace mucho calor.");
} else if (temperatura >= 20 && temperatura <= 30) {
    console.log("El clima es templado.");
} else if (temperatura > 10) {
    console.log("El clima es fresco.");
} else {
    console.log("Hace frío.");
}
```

#### Ejemplo con `switch`:

Este ejemplo muestra cómo se puede usar la declaración `switch` para manejar múltiples casos de una variable:

```javascript
let dia = "miércoles";

switch (dia) {
    case "lunes":
        console.log("Es lunes.");
        break;
    case "martes":
        console.log("Es martes.");
        break;
    case "miércoles":
        console.log("Es miércoles.");
        break;
    case "jueves":
        console.log("Es jueves.");
        break;
    case "viernes":
        console.log("Es viernes.");
        break;
    default:
        console.log("Es fin de semana.");
        break;
}
```

#### Ejemplo con `ternary`:

El operador ternario (`? :`) es una forma abreviada de escribir una condición `if...else`:

```javascript
let edad = 18;
let mensaje = edad >= 18 ? "Eres mayor de edad." : "Eres menor de edad.";
console.log(mensaje);
```

#### Ejemplo con `if...else` anidados:

Puedes usar condicionales `if...else` anidados para manejar condiciones más complejas:

```javascript
let puntaje = 85;

if (puntaje >= 90) {
    console.log("Excelente");
} else if (puntaje >= 80) {
    console.log("Muy bien");
} else if (puntaje >= 70) {
    console.log("Bien");
} else {
    console.log("Necesita mejorar");
}
```

Estos ejemplos ilustran diferentes formas de usar condicionales en JavaScript para tomar decisiones en el código según las condiciones dadas.

### ¿Qué es un operador ternario?

En JavaScript, un operador ternario es una forma concisa de escribir una declaración condicional (`if-else`) en una sola línea. También se le conoce como el operador condicional. La sintaxis básica del operador ternario es:

```javascript
condición ? expresiónSiVerdadero : expresiónSiFalso
```

El operador ternario evalúa una condición, y si es verdadera, devuelve el resultado de `expresiónSiVerdadero`. Si la condición es falsa, devuelve el resultado de `expresiónSiFalso`.

Por ejemplo, supongamos que quieres verificar si un número es par o impar y mostrar un mensaje en consecuencia:

```javascript
let numero = 5;
let mensaje = (numero % 2 === 0) ? "El número es par" : "El número es impar";
console.log(mensaje); // Salida: "El número es impar"
```

En este ejemplo, si el número es divisible por 2, el operador ternario devuelve la cadena "El número es par"; de lo contrario, devuelve "El número es impar". El resultado se almacena en la variable `mensaje`.





### ¿Cuál es la diferencia entre una declaración de función y una expresión de función?

En JavaScript, hay una diferencia importante entre una declaración de función y una expresión de función.

1. **Declaración de función**:

   - Se define utilizando la palabra clave `function` seguida por el nombre de la función y los parámetros (si los hay).

   - Una declaración de función se eleva **(hoisting)** al comienzo de su contexto de ejecución. Esto significa que puedes llamar a la función antes de que se declare en el código.

   - Ejemplo:

     ```javascript
     // Puedes llamar a la función antes de su declaración
     saludar();
     
     function saludar() {
         console.log('¡Hola!');
     }
     ```

2. **Expresión de función**:

   - En una expresión de función, se define una función y se le asigna a una variable. No tiene nombre, pero puedes darle uno si lo deseas (función con nombre o anónima).

   - Una expresión de función no se eleva, lo que significa que no puedes llamar a la función antes de que se defina.

   - Ejemplo:

     ```javascript
     // No puedes llamar a la función antes de su declaración
     // decirHola(); // Esto daría un error
     
     const decirHola = function() {
         console.log('¡Hola!');
     };
     
     decirHola(); // Llamada a la función
     ```

En resumen, la `declaración de función` se eleva en su contexto de ejecución, mientras que la `expresión de función` no. Esta diferencia puede tener un impacto en cómo se escriben y se estructuran los programas en JavaScript.


### ¿Qué es la palabra clave **"this"** en JS?

En JavaScript, la palabra clave `this` se utiliza para referirse a un objeto específico dependiendo de dónde se utilice. El valor de `this` cambia en función del contexto en el que se use. Es importante tener en cuenta cómo el contexto puede cambiar el valor de `this` y cómo las funciones flecha se comportan de manera diferente con respecto a `this`.

Veamos ejemplos de cómo se comporta la palabra clave `this` en los diferentes contextos de JavaScript mencionados arriba:

1. **En el ámbito global**: `this` se refiere al objeto global, que es `window` en navegadores o `global` en Node.js.

   ```javascript
   console.log(this); // En un entorno de navegador, esto será `window`.
   ```

2. **En una función regular**: `this` se refiere al objeto que invoca la función. Si la función es llamada desde un objeto específico, `this` se refiere a ese objeto.

   ```javascript
   function regularFunction() {
       console.log(this);
   }
   
   const obj = {
       name: "Objeto",
       method: regularFunction,
   };
   
   regularFunction(); // Llamado en el ámbito global, `this` es `window` o `global`.
   obj.method(); // Llamado desde `obj`, `this` se refiere a `obj`.
   ```

3. **En un método de objeto**: `this` se refiere al objeto que contiene el método.

   ```javascript
   const obj = {
       name: "Objeto",
       method: function() {
           console.log(this);
       }
   };
   
   obj.method(); // Llamado desde `obj`, `this` se refiere a `obj`.
   ```

4. **Dentro de un evento en DOM**: `this` se refiere al elemento DOM que disparó el evento.

   ```javascript
   document.getElementById("miBotón").addEventListener("click", function(evento) {
       console.log(this); // `this` se refiere al elemento DOM que disparó el evento (el botón).
   });
   ```

5. **Dentro de una función flecha**: `this` no tiene su propio valor, sino que toma el valor de `this` del contexto de la función envolvente.

   ```javascript
   const obj = {
       name: "Objeto",
       method: function() {
           const arrowFunction = () => {
               console.log(this);
           };
           arrowFunction();
       }
   };
   
   obj.method(); // `this` dentro de la función flecha se refiere a `obj`, ya que toma el contexto de la función envolvente.
   ```
1. **Con `call`, `apply` o `bind`**: `this` se puede cambiar explícitamente pasando un objeto como argumento a estas funciones.

   ```javascript
   function regularFunction() {
       console.log(this);
   }
   
   const obj = {
       name: "Objeto",
   };
   
   regularFunction.call(obj); // Llama a `regularFunction` con `this` siendo `obj`.
   regularFunction.apply(obj); // Llama a `regularFunction` con `this` siendo `obj`.
   
   const boundFunction = regularFunction.bind(obj);
   boundFunction(); // `this` dentro de `regularFunction` es `obj` porque se usó `bind`.
   ```
