Antes de explicar que es la librería JUnit y que función cumple a la hora de la codificación de nuestro proyecto, hay que tener una idea de lo que es una **prueba unitaria**.

# ¿Qué es una prueba unitaria?
Una prueba unitaria es una manera de como podemos probar el funcionamiento del código que estamos desarrollando, explicándolo de mejor manera podemos resumir que una prueba unitaria se encarga de aislar una parte del código y comprobar que funciona correctamente. Son pequeñas pruebas que validan el comportamiento de un objeto y la lógica.
Con ellas se detectan antes errores que no se podrían detectar hasta fases más avanzadas como las pruebas de sistema, de integración e incluso en la fase de prueba.
En conclusión, realizar pruebas unitarias supone un ahorro de tiempo.

Explicando un poco en lo que consiste una prueba unitaria podemos entender qué es la librería JUnit y para que sirve.

## ¿Qué es JUnit y cuál es su función?

Fue creado por Erich Gamma y Kent Beck es uno de los frameworks(estructuturas) de tests unitarios conocido como xUnit, originados por SUnit.

Es una librería que nos ayudará en la realización de nuestros test automáticos de prueba. **Ojo** la librería no codifica automáticamente los test, eso tienes que hacerlo tú, pero la librería te ayuda a presentar los resultados y ejecutar los test.

### Características de JUnit:
1. Anotaciones para definir métodos de prueba.
2. Afirmaciones para verificar resultados.
3. Anotaciones para definir métodos adicionales pre y post prueba.
4. Controlar excepciones, tiempos de prueba.
5. Parametrización de datos.
6. Diferentes Runners para guiar la ejecución de pruebas.

**Conceptos Básicos:**

* Test Case
Es una clase Java que contendrá un conjunto de **Test methods**
* Test Methods
Son métodos que implementan pruebas unitarias o de integración, aunque podrían ser test de sistema.
Deben indicarse con la anotación **@Test**.
Tienen que ser **públicos** y **no devolver parámetros**
* 
