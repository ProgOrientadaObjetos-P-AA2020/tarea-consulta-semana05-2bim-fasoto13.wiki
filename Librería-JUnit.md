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

* **Test Case**: 
Es una clase Java que contendrá un conjunto de **Test methods**
* **Test Methods**: 
Son métodos que implementan pruebas unitarias o de integración, aunque podrían ser test de sistema.
Deben indicarse con la anotación **@Test**.
Tienen que ser **públicos** y **no devolver parámetros**
* **Asserts**: 
Para realizar **validaciones** en nuestros métodos de prueba, utilizamos las condiciones de aceptación.
![](https://raw.githubusercontent.com/ProgOrientadaObjetos-P-AA2020/tarea-consulta-semana05-2bim-fasoto13/master/Annotation%202020-07-06%20174335.jpg)
* **Future Methods**: 
@BeforeClass
@Before
@After
@AfterClass

**Bibliografía:**

1. JUnit. (s. f.). Recuperado 6 de julio de 2020, de https://prezi.com/ek8-217i1fko/junit/?frame=835a40ed01515bef000b59a306451a8ab59d67c4
2. ¿Qué son las pruebas unitarias y cómo llevar una a cabo? (s. f.). Recuperado 6 de julio de 2020, de https://www.yeeply.com/blog/que-son-pruebas-unitarias/
3. Ejemplo sencillo con JUnit. (s. f.). Recuperado 6 de julio de 2020, de http://www.chuidiang.org/java/herramientas/test-automaticos/ejemplo-junit.php
4. JUnit – Project Information. (s. f.). Recuperado 6 de julio de 2020, de https://junit.org/junit4/project-info.html
