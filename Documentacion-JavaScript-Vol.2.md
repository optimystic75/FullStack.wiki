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

