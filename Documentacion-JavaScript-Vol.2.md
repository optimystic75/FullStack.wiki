## DOCUMENTACION JAVASCRIPT (M4C8)

### ¿Qué tipo de bucles hay en JS?

En JavaScript, hay varios tipos de bucles que puedes usar para ejecutar código repetidamente. Los más comunes son:

1. **`for` loop** (bucle `for`): Este bucle se usa cuando sabes cuántas veces quieres repetir un bloque de código. Tiene una estructura que incluye la inicialización, la condición y la actualización:

   ```javascript
   for (let i = 0; i < 10; i++) {
       console.log(i);
   }
   ```

2. **`while` loop** (bucle `while`): Este bucle se usa cuando quieres repetir un bloque de código mientras se cumpla una condición. Se evalúa la condición antes de cada iteración:

   ```javascript
   let i = 0;
   while (i < 10) {
       console.log(i);
       i++;
   }
   ```

3. **`do...while` loop** (bucle `do...while`): Este bucle es similar al `while`, pero la condición se evalúa después de ejecutar el bloque de código al menos una vez:

   ```javascript
   let i = 0;
   do {
       console.log(i);
       i++;
   } while (i < 10);
   ```

4. **`for...in` loop** (bucle `for...in`): Este bucle se usa para iterar sobre las propiedades enumerables de un objeto. Se utiliza con objetos:

   ```javascript
   const obj = { a: 1, b: 2, c: 3 };
   for (let key in obj) {
       console.log(key + ': ' + obj[key]);
   }
   ```

5. **`for...of` loop** (bucle `for...of`): Este bucle se usa para iterar sobre elementos de un objeto iterable, como un array o una cadena:

   ```javascript
   const arr = [1, 2, 3];
   for (let value of arr) {
       console.log(value);
   }
   ```

He aqui unos ejemplos gráficos del funcionamiento de los bucles:

<img width="248" alt="bucle-for" src="https://github.com/optimystic75/FullStack/assets/149194577/900b7f73-a9ee-453d-bb63-7a9a3a318c54">
<img width="178" alt="bucle-while" src="https://github.com/optimystic75/FullStack/assets/149194577/690801d0-4363-4cc7-8e0e-b285b83f5854">

Estos son los tipos principales de bucles en JavaScript. Cada uno tiene su uso específico dependiendo del tipo de datos que estás iterando y cómo deseas manejar la iteración.

### ¿Cuáles son las diferencias entre const, let y var?

![const var let](https://github.com/optimystic75/FullStack/assets/149194577/583755ca-cd1f-4898-9cf4-335f71053f1a)


En JavaScript, `var`, `let` y `const` son palabras clave utilizadas para declarar variables, pero tienen diferencias significativas en términos de alcance y capacidad de reasignación. 

1. **`var`**:
   - **Alcance**: `var` tiene un alcance de función o global. Si declaras una variable con `var` dentro de una función, será accesible solo dentro de esa función. Si se declara fuera de una función, será global.
   - **Hoisting**: Las variables declaradas con `var` son "elevadas" (hoisted) al principio del alcance, lo que significa que puedes usar la variable antes de declararla, pero tendrá el valor `undefined`.
   - **Reasignación**: Las variables declaradas con `var` pueden ser reasignadas y redeclaradas dentro del mismo alcance sin restricciones.

2. **`let`**:
   - **Alcance**: `let` tiene un alcance de bloque, lo que significa que la variable solo es accesible dentro del bloque (`{}`) en el que se declara.
   - **Hoisting**: Aunque `let` también es "hoisted", no se puede usar antes de declararla dentro de su bloque; hacerlo genera un error.
   - **Reasignación**: Las variables declaradas con `let` pueden ser reasignadas, pero no se pueden redeclarar dentro del mismo bloque.

3. **`const`**:
   - **Alcance**: Al igual que `let`, `const` tiene un alcance de bloque.
   - **Hoisting**: Las variables declaradas con `const` también son "hoisted", pero con la misma restricción de `let`, no se puede usar antes de declararla.
   - **Inmutabilidad**: Una variable declarada con `const` no puede ser reasignada después de su declaración inicial. Sin embargo, si es un objeto o array, sus propiedades o elementos pueden ser modificados.

![var-let-const (1)](https://github.com/optimystic75/FullStack/assets/149194577/12ecfa4b-9325-4867-a544-403044668426)

En resumen, `var` tiene un alcance de función o global y puede ser reasignada y redeclarada, mientras que `let` y `const` tienen un alcance de bloque. `let` permite la reasignación pero no la redeclaración en el mismo bloque, mientras que `const` es inmutable en términos de reasignación.

Veamos ejemplos prácticos que demuestren cómo funcionan `var`, `let`, y `const` en JavaScript:

1. **`var`**:

   - Alcance de función o global:

     ```javascript
     function exampleVar() {
         var x = 10;
         if (true) {
             var y = 20;
         }
         console.log(x); // Accede a x (10)
         console.log(y); // Accede a y (20), incluso fuera del bloque if
     }
     exampleVar();
     console.log(typeof y); // Accede a y fuera de la función; no es posible
     ```

   - Hoisting:

     ```javascript
     console.log(a); // undefined (la declaración de var se eleva)
     var a = 5;
     console.log(a); // 5
     ```

2. **`let`**:

   - Alcance de bloque:

     ```javascript
     function exampleLet() {
         let x = 10;
         if (true) {
             let y = 20;
             console.log(y); // Accede a y dentro del bloque if (20)
         }
         console.log(x); // Accede a x (10)
         // console.log(y); // Error: y no está definido fuera del bloque if
     }
     exampleLet();
     ```

   - Hoisting y bloqueo temporal:

     ```javascript
     console.log(typeof b); // "undefined" porque b no está definida todavía
     // console.log(b); // Error: ReferenceError
     let b = 5;
     ```

3. **`const`**:

   - Alcance de bloque:

     ```javascript
     function exampleConst() {
         const x = 10;
         if (true) {
             const y = 20;
             console.log(y); // Accede a y dentro del bloque if (20)
         }
         console.log(x); // Accede a x (10)
         // console.log(y); // Error: y no está definido fuera del bloque if
     }
     exampleConst();
     ```

   - Inmutabilidad:

     ```javascript
     const x = 5;
     // x = 10; // Error: No se puede reasignar una variable declarada con const
     
     const arr = [1, 2, 3];
     arr.push(4); // Está permitido modificar el contenido del array
     console.log(arr); // [1, 2, 3, 4]
     
     const obj = { key: 'value' };
     obj.key = 'new value'; // Está permitido modificar propiedades del objeto
     console.log(obj); // { key: 'new value' }
     ```

Estos ejemplos muestran cómo `var`, `let`, y `const` tienen diferentes comportamientos en términos de alcance, hoisting y capacidad de reasignación. Recuerda que `let` y `const` son preferidos sobre `var` en la mayoría de los casos debido a su comportamiento más predecible en términos de alcance.


### ¿Qué es una función de flecha?

![1_KDcs0lfLUWu5RqllLcoaVA](https://github.com/optimystic75/FullStack/assets/149194577/3589fb26-6a47-465e-ba78-5295e693f726)


En JavaScript, una función de flecha es una forma más concisa de definir una función. Fue introducida en ECMAScript 6 (ES6) y proporciona una sintaxis más breve en comparación con las funciones tradicionales. Las funciones de flecha se caracterizan por la siguiente sintaxis:

```javascript
// Función de flecha con parámetros
const nombreFuncion = (param1, param2) => {
    // Cuerpo de la función
    return resultado;
};

// Función de flecha sin parámetros
const nombreFuncion = () => {
    // Cuerpo de la función
    return resultado;
};

// Función de flecha con un solo parámetro (puede omitirse el paréntesis)
const nombreFuncion = param1 => {
    // Cuerpo de la función
    return resultado;
};

// Si el cuerpo de la función consiste en una única expresión, puedes omitir la palabra clave `return` y las llaves `{}`:
const nombreFuncion = (param1, param2) => resultado;
```

Algunas características clave de las funciones de flecha son:

1. **Sintaxis más concisa**: Las funciones de flecha pueden ser más cortas y legibles, especialmente cuando la función es pequeña.

2. **No tiene su propio `this`**: Las funciones de flecha no crean su propio contexto de `this`, por lo que heredan el `this` de su entorno léxico (del contexto en el que fueron definidas). Esto puede hacer que el comportamiento de `this` sea más predecible, especialmente en callbacks.

3. **No tiene `arguments`**: Las funciones de flecha no tienen el objeto `arguments` que contiene los argumentos de la función. Si necesitas los argumentos, debes usar los parámetros definidos en la función.

4. **No se puede utilizar como constructor**: Dado que las funciones de flecha no tienen un objeto `this` propio, no se pueden utilizar como constructores con la palabra clave `new`.

En resumen, las funciones de flecha son una forma moderna y concisa de definir funciones en JavaScript y tienen diferencias significativas en el comportamiento de `this` en comparación con las funciones tradicionales.

Veamos algunos ejemplos de funciones de flecha en JavaScript para ilustrar diferentes situaciones y usos:

#### Ejemplo básico de función de flecha

Una función de flecha que suma dos números:

```javascript
const sumar = (a, b) => a + b;

console.log(sumar(3, 4)); // Salida: 7
```

#### Función de flecha con un solo parámetro

Si una función de flecha tiene un solo parámetro, puedes omitir los paréntesis alrededor del parámetro:

```javascript
const cuadrado = x => x * x;

console.log(cuadrado(5)); // Salida: 25
```

#### Función de flecha sin parámetros

Una función de flecha que no tiene parámetros y simplemente devuelve un valor fijo:

```javascript
const saludar = () => '¡Hola!';

console.log(saludar()); // Salida: ¡Hola!
```

#### Función de flecha con un cuerpo de varias líneas

Si la función de flecha tiene más de una línea de código en su cuerpo, se utilizan llaves `{}` para envolver el bloque de código y la palabra clave `return` para devolver un valor (si es necesario):

```javascript
const multiplicar = (a, b) => {
    const resultado = a * b;
    return resultado;
};

console.log(multiplicar(3, 4)); // Salida: 12
```

#### Función de flecha como callback

Las funciones de flecha se utilizan a menudo como **callbacks** debido a su sintaxis concisa:

```javascript
const numeros = [1, 2, 3, 4, 5];

const cuadrados = numeros.map(num => num * num);

console.log(cuadrados); // Salida: [1, 4, 9, 16, 25]
```

#### Función de flecha y `this`

Como se mencionó anteriormente, las funciones de flecha no tienen su propio contexto `this`, sino que heredan el `this` del contexto léxico circundante. Esto puede ser útil cuando trabajas con objetos:

```javascript
const persona = {
    nombre: 'Juan',
    saludar: function() {
        // Usando una función de flecha para mantener el contexto de `this`
        setTimeout(() => {
            console.log(`Hola, soy ${this.nombre}`);
        }, 1000);
    }
};

persona.saludar(); // Salida: Hola, soy Juan
```

Estos son solo algunos ejemplos para ilustrar cómo se pueden usar las funciones de flecha en JavaScript. Puedes experimentar con estas funciones para entender mejor sus características y diferencias con las funciones tradicionales.



### ¿Qué es la deconstrucción de variables?

La **deconstrucción de variables**, también conocida como `desestructuración` o `desempacado`, es una característica de algunos lenguajes de programación que permite extraer valores de estructuras de datos como listas, tuplas, objetos o diccionarios y asignarlos a variables individuales en una sola operación. Esto facilita trabajar con estructuras complejas de datos al asignar partes de ellas a variables específicas, lo que puede hacer que el código sea más claro y conciso.

![destructuring-array](https://github.com/optimystic75/FullStack/assets/149194577/a40f4942-1a98-4ee1-bbca-ed053588809e)

En JavaScript, la deconstrucción de variables (también conocida como desestructuración) es una técnica que te permite extraer valores de `arrays`, `objetos` o `estructuras complejas` y asignarlos a variables individuales de forma concisa y legible. Esta característica se introdujo en **ECMAScript 6 (ES6)**, por lo que es ampliamente utilizada en el desarrollo moderno de JavaScript.

Veamos algunos ejemplos de cómo puedes deconstruir arrays y objetos en JavaScript:

#### Desestructuración de arrays

Puedes extraer valores de un array y asignarlos a variables individuales utilizando la sintaxis de desestructuración:

```javascript
const array = [1, 2, 3, 4, 5];

// Desestructuración del array
const [a, b, c] = array;

console.log(a); // 1
console.log(b); // 2
console.log(c); // 3

// También puedes ignorar algunos elementos
const [, , third] = array;
console.log(third); // 3

// Desestructuración con rest (el resto de los elementos)
const [first, ...rest] = array;
console.log(first); // 1
console.log(rest); // [2, 3, 4, 5]
```

#### Desestructuración de objetos

Puedes extraer valores de un objeto y asignarlos a variables individuales utilizando la sintaxis de desestructuración:

```javascript
const objeto = {
  nombre: 'Juan',
  edad: 30,
  ciudad: 'Madrid',
};

// Desestructuración del objeto
const { nombre, edad, ciudad } = objeto;

console.log(nombre); // Juan
console.log(edad); // 30
console.log(ciudad); // Madrid

// También puedes cambiar el nombre de las variables durante la desestructuración
const { nombre: nombreUsuario, edad: edadUsuario } = objeto;

console.log(nombreUsuario); // Juan
console.log(edadUsuario); // 30

// Desestructuración con valores predeterminados
const { pais = 'España' } = objeto;
console.log(pais); // España (valor predeterminado)
```

Estos ejemplos ilustran cómo se pueden desestructurar arrays y objetos en JavaScript. La desestructuración facilita la manipulación de datos y puede hacer que tu código sea más legible y conciso.



### ¿Qué hace el operador de extensión en JS?

![spread_syntax_react](https://github.com/optimystic75/FullStack/assets/149194577/adbbfae3-1a09-4a7d-81ff-5370032b4174)

El **operador de extensión** en JavaScript se representa con tres puntos (`...`). Se utiliza para expandir un objeto iterable, como un array o una cadena, en elementos individuales. El `spread operator` es muy útil en diversas situaciones:

1. **Combinar arrays**: Puedes usar el spread operator para combinar dos o más arrays en uno solo:

   ```javascript
   const array1 = [1, 2, 3];
   const array2 = [4, 5, 6];
   const combinedArray = [...array1, ...array2];
   console.log(combinedArray); // [1, 2, 3, 4, 5, 6]
   ```

2. **Copiar arrays u objetos**: Puedes crear una copia superficial de un array u objeto utilizando el spread operator:

   ```javascript
   const originalArray = [1, 2, 3];
   const copyArray = [...originalArray];
   
   const originalObject = {a: 1, b: 2};
   const copyObject = {...originalObject};
   ```

3. **Agregar elementos a un array**: Puedes agregar elementos a un array existente utilizando el spread operator:

   ```javascript
   const array = [1, 2, 3];
   const newArray = [...array, 4, 5];
   console.log(newArray); // [1, 2, 3, 4, 5]
   ```

4. **Descomponer argumentos**: Puedes usar el spread operator para descomponer un array en argumentos individuales de una función:

   ```javascript
   const numbers = [1, 2, 3];
   function sum(a, b, c) {
       return a + b + c;
   }
   const result = sum(...numbers);
   console.log(result); // 6
   ```

5. **Combinar objetos**: Puedes usar el spread operator para combinar propiedades de varios objetos en uno solo:

   ```javascript
   const obj1 = { a: 1, b: 2 };
   const obj2 = { b: 3, c: 4 };
   const combinedObject = { ...obj1, ...obj2 };
   console.log(combinedObject); // { a: 1, b: 3, c: 4 }
   ```

El spread operator facilita trabajar con datos y permite escribir código más limpio y legible en muchas situaciones.



### ¿Qué es la programación orientada a objetos?

La programación orientada a objetos (POO) es un paradigma de programación que se centra en el uso de objetos para organizar y estructurar el código. Los objetos son entidades que combinan datos (en forma de atributos o propiedades) y comportamiento (en forma de métodos o funciones). En POO, el diseño de los programas se basa en crear clases, que son plantillas para definir objetos.


![POO copia](https://github.com/optimystic75/FullStack/assets/149194577/9a7e2a2e-8b60-4b96-9428-7a478e60d52c)


Aquí hay algunos conceptos clave de la programación orientada a objetos:

1. **Clase**: Es una plantilla o modelo que define los atributos y métodos que deben tener los objetos de ese tipo. Una clase puede ser vista como un diseño a partir del cual se crean los objetos.

2. **Objeto**: Es una instancia de una clase. Los objetos contienen datos y métodos que operan sobre esos datos. Los objetos pueden interactuar entre sí mediante el intercambio de mensajes.

3. **Encapsulamiento**: Es el principio de ocultar los detalles internos de un objeto y exponer solo una interfaz pública. Esto significa que los atributos y métodos de un objeto pueden ser declarados como privados, protegidos o públicos según el nivel de acceso deseado.

4. **Herencia**: Es un mecanismo que permite crear una nueva clase (clase derivada o subclase) a partir de una clase existente (clase base o superclase). La subclase hereda los atributos y métodos de la superclase y puede agregar sus propios atributos y métodos o modificar los existentes.

5. **Polimorfismo**: Es la capacidad de un objeto para tomar muchas formas. En términos de métodos, esto significa que un método puede comportarse de diferentes maneras según el objeto que lo llame. Por ejemplo, dos objetos diferentes pueden responder de forma distinta a la misma llamada de método, lo que se logra mediante la sobrecarga y la sobrescritura de métodos.

Estos conceptos juntos permiten que los desarrolladores creen software más modular, flexible y fácil de mantener. Los lenguajes de programación que soportan este paradigma incluyen Java, C++, Python, Ruby, entre otros.

En `JavaScript`, la programación orientada a objetos se puede implementar utilizando **clases, objetos, y otras características** como la **herencia y el polimorfismo**. A continuación, se presentan algunos ejemplos para ilustrar los conceptos de la programación orientada a objetos en JavaScript:

#### Clase y Objeto

Puedes definir una clase utilizando la palabra clave `class` y crear objetos (instancias) de esa clase:

```javascript
class Persona {
    constructor(nombre, edad) {
        this.nombre = nombre; // atributo de instancia
        this.edad = edad; // atributo de instancia
    }
    
    saludar() {
        // método que muestra un saludo
        console.log(`Hola, soy ${this.nombre} y tengo ${this.edad} años.`);
    }
}

// Crear un objeto (instancia) de la clase Persona
const persona1 = new Persona("Juan", 30);
persona1.saludar(); // Salida: "Hola, soy Juan y tengo 30 años."
```

#### Encapsulamiento

En JavaScript, puedes controlar el acceso a los atributos y métodos de una clase usando la palabra clave `#` para definir atributos y métodos privados:

```javascript
class CuentaBancaria {
    #saldo; // atributo privado
    
    constructor(saldoInicial) {
        this.#saldo = saldoInicial;
    }
    
    depositar(cantidad) {
        this.#saldo += cantidad;
    }
    
    retirar(cantidad) {
        if (cantidad <= this.#saldo) {
            this.#saldo -= cantidad;
        } else {
            console.log("Fondos insuficientes");
        }
    }
    
    consultarSaldo() {
        return this.#saldo;
    }
}

// Crear un objeto de la clase CuentaBancaria
const cuenta = new CuentaBancaria(100);
cuenta.depositar(50);
cuenta.retirar(30);
console.log(cuenta.consultarSaldo()); // Salida: 120
```

#### Herencia

Puedes definir una clase que hereda de otra utilizando la palabra clave `extends`:

```javascript
class Vehiculo {
    constructor(marca, modelo) {
        this.marca = marca;
        this.modelo = modelo;
    }
    
    mostrarInformacion() {
        console.log(`Marca: ${this.marca}, Modelo: ${this.modelo}`);
    }
}

class Coche extends Vehiculo {
    constructor(marca, modelo, color) {
        // Llamar al constructor de la clase base
        super(marca, modelo);
        this.color = color; // atributo adicional
    }
    
    mostrarInformacion() {
        // Sobrescribir el método de la clase base
        super.mostrarInformacion(); // Llamar al método de la clase base
        console.log(`Color: ${this.color}`);
    }
}

// Crear un objeto de la clase Coche
const coche1 = new Coche("Toyota", "Corolla", "Rojo");
coche1.mostrarInformacion();
// Salida: 
// Marca: Toyota, Modelo: Corolla
// Color: Rojo
```

#### Polimorfismo

El polimorfismo se puede implementar a través de la sobrescritura de métodos en subclases:

```javascript
class Animal {
    hacerSonido() {
        console.log("El animal hace un sonido.");
    }
}

class Perro extends Animal {
    hacerSonido() {
        console.log("El perro ladra.");
    }
}

class Gato extends Animal {
    hacerSonido() {
        console.log("El gato maúlla.");
    }
}

const miPerro = new Perro();
const miGato = new Gato();

miPerro.hacerSonido(); // Salida: "El perro ladra."
miGato.hacerSonido(); // Salida: "El gato maúlla."
```

Estos ejemplos muestran cómo se puede usar JavaScript para implementar conceptos de la programación orientada a objetos, como clases, encapsulamiento, herencia y polimorfismo.



### ¿Qué es una promesa en JS?

Una promesa en `JavaScript` es un objeto que representa la eventual terminación (o falla) de una operación asincrónica y su valor resultante. En términos sencillos, es una forma de manejar **operaciones asíncronas** de una manera más organizada y manejable que los tradicionales **callbacks**.

Una promesa puede estar en uno de los siguientes estados:

- **Pendiente**: La operación está en proceso y aún no ha terminado.
- **Cumplida**: La operación se completó con éxito y la promesa contiene el valor resultante.
- **Rechazada**: La operación falló y la promesa contiene el motivo del rechazo.

![promises](https://github.com/optimystic75/FullStack/assets/149194577/9ffb2358-28ad-428e-a345-4875ced17214)


Puedes crear una promesa utilizando el constructor `Promise`:

```javascript
let promesa = new Promise((resolve, reject) => {
    // Código asincrónico aquí
    if (/* operación exitosa */) {
        resolve(valor);
    } else {
        reject(error);
    }
});
```

Para trabajar con el valor resultante de la promesa, puedes usar los métodos `then()` y `catch()`:

- `then()` se utiliza para manejar el caso en el que la promesa se cumple. Toma una función de callback que se ejecutará cuando la promesa se cumpla con éxito.
- `catch()` se utiliza para manejar el caso en el que la promesa se rechaza. Toma una función de callback que se ejecutará cuando la promesa falle.

Por ejemplo:

```javascript
let promesa = new Promise((resolve, reject) => {
    setTimeout(() => {
        const exito = true;
        if (exito) {
            resolve('Operación exitosa');
        } else {
            reject('Operación fallida');
        }
    }, 1000);
});

promesa
    .then((valor) => {
        console.log(valor); // Se ejecuta si la promesa se cumple
    })
    .catch((error) => {
        console.error(error); // Se ejecuta si la promesa se rechaza
    });
```

También puedes usar el método `finally()` para ejecutar una función cuando la promesa se resuelva o se rechace:

```javascript
promesa
    .then((valor) => {
        console.log(valor);
    })
    .catch((error) => {
        console.error(error);
    })
    .finally(() => {
        console.log('Operación finalizada');
    });
```

El siguiente gráfico ilustra el funcionamiento de las **Promesas** en JavaScript:

![Captura de Pantalla 2024-05-16 a las 0 28 19](https://github.com/optimystic75/FullStack/assets/149194577/78eeddbc-1e9a-45b5-850b-023a92271939)


Las promesas se han vuelto una parte integral de la programación asincrónica en JavaScript, especialmente desde la introducción de `async` y `await` para manejar promesas de forma más legible.



### ¿Qué hacen async y await por nosotros?

Empecemos por aclarar la diferencia entre código `Síncrono vs Asíncrono`

Un código `síncrono` es aquel código donde cada instrucción espera a la anterior para ejecutarse mientras que un `código asíncrono` no espera a las instrucciones diferidas y continúa con su ejecución:

![1_Y41dOkntUbR3I4UCJBx9Xg](https://github.com/optimystic75/FullStack/assets/149194577/498ef383-af92-41c4-b82b-e7c78939f5ca)

`async` y `await` son palabras clave en programación que se utilizan para manejar **código asíncrono** de una manera más legible y estructurada. Se utilizan en muchos lenguajes de programación, incluidos **JavaScript** y **Python**, para facilitar el trabajo con operaciones que pueden tardar en completarse, como llamadas a bases de datos, solicitudes de red o cualquier otra operación que implique E/S (entrada/salida). 

**async**:

- La palabra clave `async` se utiliza para definir una función que debe ejecutarse de forma **asíncrona**.
- Cuando se marca una función con `async`, esa función automáticamente devuelve una promesa (en JavaScript) o un objeto similar a una futura (en Python) que puede ser esperada.
- Permite que una función realice operaciones asincrónicas, como solicitar datos de un servidor, y que continúe con el flujo del programa mientras espera que la operación se complete.

**await**:

- `await` se utiliza dentro de una función `async` para pausar la ejecución de la función hasta que una promesa o un objeto similar a una futura se resuelva.
- Permite escribir código asíncrono de una manera similar al código sincrónico, lo que facilita la lectura y el mantenimiento del código.
- Cuando `await` se encuentra en el código, la función se pausa hasta que la operación asincrónica se complete, luego continúa con la ejecución del código siguiente.

En resumen, **async** y **await** permiten escribir y manejar operaciones asincrónicas de una manera más legible y estructurada, haciendo que el código sea más fácil de entender y evitando el "callback hell" (anidamiento excesivo de funciones de devolución de llamada).

Veamos unos ejemplos de cómo usar `async` y `await` en dos lenguajes de programación comunes: `JavaScript` y `Python`.

#### JavaScript

**Uso de `async` y `await` para manejar una llamada a una API en JavaScript:**

```javascript
// Definir una función async
async function fetchData() {
    try {
        // Hacer una solicitud a una API y esperar su respuesta
        let response = await fetch('https://api.example.com/data');
        
        // Convertir la respuesta a formato JSON y esperar su finalización
        let data = await response.json();
        
        // Utilizar los datos obtenidos de la API
        console.log(data);
    } catch (error) {
        // Manejar errores en la solicitud
        console.error('Error fetching data:', error);
    }
}

// Llamar a la función async
fetchData();
```

En este ejemplo, la función `fetchData()` está marcada como `async`, lo que significa que puede contener `await`. Dentro de la función, `await` se utiliza para esperar la respuesta de una llamada a `fetch()` y luego para esperar la conversión a JSON de esa respuesta. La función se pausará en cada `await` hasta que la operación se complete.

#### Python

**Uso de `async` y `await` para manejar operaciones de E/S en Python:**

```python
import aiohttp
import asyncio

# Definir una función async
async def fetch_data():
    url = 'https://api.example.com/data'
    
    # Crear una sesión HTTP asíncrona
    async with aiohttp.ClientSession() as session:
        # Hacer una solicitud GET y esperar la respuesta
        async with session.get(url) as response:
            # Leer la respuesta como JSON y esperar su finalización
            data = await response.json()
            
            # Utilizar los datos obtenidos de la API
            print(data)

# Correr la función async utilizando un loop de eventos
asyncio.run(fetch_data())
```

En este ejemplo, `fetch_data()` es una función `async` en Python, por lo que puede contener `await`. Dentro de la función, `await` se utiliza para esperar la respuesta de una solicitud HTTP asíncrona y luego para esperar la lectura de los datos JSON de esa respuesta. Para ejecutar la función `async`, se utiliza `asyncio.run()` que crea un bucle de eventos y ejecuta la función asíncrona.