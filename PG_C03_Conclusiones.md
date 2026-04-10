# Conclusiones: Intervalos de medidas y valores anómalos

En este apartado se analizan los umbrales calculados (Q1 y Q3), desglosando los resultados por autor y ámbito en el que se ha calculado cada métrica.

## Métricas de Ámbito: Clase
Este análisis se centra en el diseño orientado a objetos y la estructura interna de las librerías.

* **Complejidad y Cohesión (WMC, LCOM5):** Se observa una gran consistencia entre los proyectos y un cumplimiento estricto de buenas prácticas.
    * El **WMC** se mantiene en un rango bajo **[1, 5]**, indicando métodos sencillos y una organización interna óptima. Es notable que estos valores son drásticamente inferiores al umbral sugerido por SourceMeter (**115**), lo que refuerza la idea de que se trata de un código de alta calidad.
    * La falta de cohesión (**LCOM5**) es mínima (máximo de 4 en JUnit 5), situándose muy por debajo del límite de **20**. Esto confirma que las clases están bien enfocadas y cumplen rigurosamente con el **principio de responsabilidad única**.

* **Herencia (DIT, NOC):** El uso de la herencia es bajo y controlado.
    * El **DIT** presenta valores bajos **[0, 1]** en general, muy alejados del umbral máximo de **5** que establece SourceMeter. En el caso del proyecto AssertJ se observa un intervalo de **[0, 2]**, algo superior al resto de los proyectos, pero totalmente normal en proyectos destinados a pruebas.
    * El **NOC es 0**, lo cual es interesante ya que se puede interpretar de dos maneras:
        * La primera y más probable es que SourceMeter no haya sido capaz de calcular los valores de esta métrica de forma correcta ya que, si observamos el número de filas distintas de 0 para cada herramienta, observamos que los valores son escasos y dispares. 
        * La otra opción es que estemos ante herramientas muy estructuradas en las que se evita el uso de jerarquías horizontales extensas, favoreciendo la simplicidad.

* **Acoplamiento (CBO, CBOI, RFC):** El acoplamiento se sitúa en niveles moderados y seguros.
    * El **CBO** se mantiene entre **[1, 4]** (con AssertJ llegando a **8**), pero con valores notablemente inferiores al umbral de **10**.
    * El **RFC** también presenta valores normales, por debajo del umbral, y en el caso del proyecto de AssertJ se observa que los valores son más altos **[5, 13]**, lo que indica un mayor abanico de métodos invocables, aunque sigue siendo excelente en comparación con el umbral de **60**.
    * El **CBOI de 0** (frente al umbral de **70**) nos puede dar indicios de que tenemos el mismo problema que ya hemos mencionado en el caso de **NOC**.

* **Visibilidad de Métodos y Atributos:**
    * **Métodos (NM):** Los intervalos son consistentes y coherentes con los resultados; se puede observar un intervalo máximo en el proyecto AssertJ **[3, 15]**, aunque se mantiene dentro de los límites de SourceMeter (**45**), sugiriendo clases con funcionalidad bien gestionada, pero mejorable.
    * **Atributos (NA, NPA, NLA, NLPA):** Todos los proyectos presentan un intervalo de **[0, 0]**. De igual manera que en el caso de **NOC**, creemos que se trata de un error de SourceMeter, aunque segun nos ha dicho la **Gemini**, esto podria ser porque las librerías de soporte de testing presentan un diseño basado en **métodos estáticos o utilitarios**.

## Métricas de Ámbito: Método
En este nivel se analiza la unidad mínima de ejecución, donde la simplicidad es el factor dominante frente a los umbrales estándar.

* **Complejidad Ciclomática (McCC):** A diferencia de análisis anteriores, aquí detectamos un valor constante de **[1, 1]** para casi todos los proyectos, y **[0, 1]** en el caso de AssertJ. Estos valores están muy por debajo del umbral de **10** establecido por SourceMeter, lo cual nos podria indicar que los métodos individuales son **extremadamente simples** sin apenas ramificaciones y bucles.

## Métricas de Ámbito: Componente
Este análisis refleja la envergadura global y la densidad de lógica de cada herramienta.

* **Tamaño (TLLOC):** Se observa una disparidad significativa basada en la naturaleza de cada proyecto, aunque todos superan ampliamente el umbral de referencia de **104**. Entre los proyectos se observa que el de JUnit 5 y AssertJ gestionan los volúmenes de código lógico más extensos (**128k y 221k** respectivamente), lo que denota una arquitectura más completa y con mayor cantidad de funcionalidades. Por otra parte Mockito y TestNG presentan componentes más compactos (**64k y 97k**), lo que refleja herramientas más especializadas o con un enfoque más acotado que un framework integral como JUnit.


## Cuestiones Finales y Discusión

### 1. ¿Convergen los estadísticos Q1 y Q3 en los diferentes proyectos seleccionados? ¿Ocurre lo mismo con la media aritmética y la mediana?

Se observa una **convergencia notable** en las métricas de ámbito de clase y método, como **WMC, LCOM5 y McCC**. En estos casos, los intervalos [Q1, Q3] son prácticamente idénticos entre los cuatro proyectos, lo que sugiere un estándar de calidad en librerías de testing basado en la simplicidad y la alta cohesión.

Sin embargo, en métricas de acoplamiento (**RFC, CBO**) y tamaño (**TLLOC**), la convergencia desaparece. Por ejemplo, AssertJ muestra una desviación clara en sus cuartiles. En cuanto a la **media y la mediana**, no hemos calculado los valores especificos para cada metrica.

### 2. ¿Es posible la evaluación automatizada de un proyecto a través de valores estadísticos de sus métricas?

Sí, es totalmente posible y es una práctica recomendada en entornos de integración continua (CI/CD). Al igual que hemos ido viendo en las practicas anteriores el uso de estadísticos permite:
* **Definir "Golden Profiles":** Establecer que cualquier clase nueva debe mantenerse dentro de los rangos [Q1, Q3] calculados históricamente.
* **Alertas Tempranas:** Si una actualización dispara la media de complejidad ciclomática por encima de los umbrales de SourceMeter, el sistema puede bloquear el *merge* automáticamente.
* **Identificación de Deuda Técnica:** Permite detectar módulos que se desvían de la norma estadística del resto del proyecto para priorizar su refactorización.

### 3. ¿Los valores de las métricas pueden depender de los tipos de software?

La respuesta corta es que Sí,totalmente. El perfil métrico de un proyecto está ligado de forma directa con su propósito funcional. Por ello podemos observar que:
* **Librerías de infraestructura/testing (como las analizadas):** Tienden a valores de atributos (NA, NPA) cercanos a **0** y una complejidad ciclomática muy baja, ya que priorizan la predictibilidad y el comportamiento sobre el estado.
* **Sistemas de Gestión (ERP/CRM):** Suelen presentar valores de **LCOM5** y **NA** mucho más elevados debido a la necesidad de mantener el estado de entidades de negocio complejas.
* **Motores Gráficos o de Cálculo:** Es habitual encontrar un **WMC** y **RFC** significativamente más altos debido a algoritmos densos que son difíciles de atomizar sin perder rendimiento.

Por tanto, no se pueden aplicar los mismos umbrales de calidad a un generador de datos de mockin que a una interfaz de usuario web.

### 4. ¿El proceso puede influir en la calidad del producto? ¿Crees que sería interesante añadir al estudio métricas de proceso? ¿Cuáles?

Sin duda, la calidad de un producto software es, en gran medida, el reflejo del rigor del proceso seguido para construirlo. Metodologías que integran ciclos cortos de retroalimentación, revisiones por pares y una cultura de automatización tienden a generar arquitecturas más limpias y menos propensas a errores estructurales.

Complementar este estudio con métricas de proceso sería de gran valor, ya que permitiría analizar la trayectoria evolutiva del código y no solo su estado actual. Integrar los siguientes indicadores ayudaría a vincular el comportamiento del equipo con la salud técnica del software:

* **Dinámica de aportaciones:** Analizar el volumen y la periodicidad de los *commits* para entender si el desarrollo es constante o si existen picos de estrés que puedan comprometer la calidad.
* **Gestión de incidencias:** Evaluar el ratio de apertura y cierre de *issues*, así como los tiempos medios de resolución, para medir la capacidad de respuesta del equipo ante la deuda técnica acumulada.
* **Grado de validación:** Medir la cobertura de los tests automatizados para confirmar que la simplicidad métrica observada en este informe se traduce realmente en una mayor facilidad para ser testado.
* **Trazabilidad de cambios:** Estudiar el historial de modificaciones por componente; esto permitiría identificar si los archivos más complejos son también los que sufren más cambios, lo que suele ser un sínto claro de diseños mejorables o inestables.
