## Introducción
Esta wiki documenta el desarrollo y la evaluación del proceso de pruebas unitarias colaborativo desarrollado en la asignatura de Diseño Avanzado de Sistemas Software. 
En este proyecto se simula un pequeño desarrollo de producto software para realizar mediciones sobre él, caracterizando tanto el producto (código de test) como el proceso (análisis de cobertura y trabajo colaborativo).

## Enunciado
En la práctica se va simular un pequeño desarrollo de un producto software para realizar mediciones sobre él.
El objetivo es establecer un caso de estudio dummy que sirva para caracterizar y evaluar tanto el producto
desarrollado como el proceso colaborativo seguido. En concreto el producto software es un código de test
y el proceso es el análisis de la cobertura de pruebas en el tiempo.
 * Descripción del caso de estudio
Dado un código de ejemplo del patrón diseño creacional Pool Object, se debe crear una batería de pruebas tal
que las coberturas de sus clases sean del 100%. El código de las clases se puede obtener en el repositorio
https://github.com/clopezno/poolobject. La batería de pruebas JUnit debe estar contenida en la clase
test.java.ubu.gii.dass.c01.ReuseblePoolTest.java.

## Solución Implementada y Plan de Pruebas:

En este caso debiamos centrarnos en la batería de pruebas JUnit de la clase ReusablePoolTest. Para alcanzar la meta de cobertura total, el plan de pruebas se diseñó de forma que que se hacia una comprobacion del flujo normal de ejecución al igual que del comportamiento del sistema ante condiciones de fallo (Excepciones). 

El diseño de las pruebas por ello aborda las siguientes aspectos criticos que detectamos de la clase ReusablePool:

* **Verificación de la unicidad (`testGetInstance`):** Se comprueba el correcto funcionamiento del patrón Singleton asociado al pool, garantizando que la inicialización no devuelve valores nulos y que múltiples llamadas retornan siempre la misma referencia en memoria.
* **Gestión de adquisición de recursos:**
    * **Casos de éxito (`testAcquireReusableSuccess`):** Se valida la correcta obtención de un objeto Reusable cuando existen instancias disponibles en el pool.
    * **Límites de capacidad (`testAcquireReusableThrowsException`):** Se somete al sistema ante una situacion anomala vaciando el pool de forma intencionada para comprobar la robustez del código, asegurando que se lanza la excepción NotFreeInstanceException cuando se solicita un recurso sin haber instancias libres.
* **Gestión de liberación de recursos:**
    * **Devolución estándar (`testReleaseReusableSuccess`):** Se verifica que los objetos prestados pueden ser devueltos al gestor sin alterar la estabilidad del sistema.
    * **Inconsistencias de estado (`testReleaseReusableThrowsException`):** Se evalúa la respuesta ante un uso indebido de la clase, forzando la liberación repetida de una misma instancia para garantizar que el sistema lo intercepta lanzando una DuplicatedInstanceException.

Para facilitar la trazabilidad y la lectura de los resultados en los flujos de integración continua, cada método de prueba ha sido documentado semánticamente mediante anotaciones @DisplayName. Asimismo, el desarrollo de esta batería se ha integrado de manera progresiva en el repositorio a través del trabajo colaborativo de los miembros del equipo.