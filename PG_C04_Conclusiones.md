## ¿Es objetiva la identificación de defectos mediante reglas de detección? Es decir ¿la regla de detección puede identificar falsos positivos en las entidades de código?

La identificación de defectos mediante reglas de detección no es un proceso estrictamente objetivo, ya que estas reglas pueden identificar falsos positivos en las entidades de código. Esto ocurre porque las herramientas aplican umbrales genéricos que no siempre consideran el contexto específico de la entidad analizada, lo que obliga al analista a realizar una revisión manual para descartar falsas alarmas y confirmar si realmente existe un defecto de diseño.  

## ¿Ayudan las métricas a localizar defectos de código?

Las métricas son una herramienta fundamental en este proceso, ya que permiten aplicar un procedimiento de medición sistemático para identificar medidas anómalas y establecer su relación directa con posibles defectos. Al analizar métricas orientadas a objetos, se pueden localizar entidades cuya estructura se desvía de los estándares de calidad, facilitando la detección de problemas de mantenibilidad.  

## ¿Todos los defectos de código pueden ser localizados con métricas de código? Indica algún ejemplo de los obtenidos después de realizar la práctica.

No todos los defectos de código pueden ser localizados con la misma facilidad mediante métricas, ya que existe una correlación variable entre la medida y el defecto según el autor. En nuestro análisis del proyecto **Freeplane**, logramos identificar con éxito defectos de tipo _Data Class_, los cuales tienen una correlación de grado 1, lo que significa que es relativamente sencillo detectarlos mediante métricas como _WMC_, _LCOM_ y _NOA_. Sin embargo, otros defectos presentan una dificultad muy alta, como es el caso de los comentarios o la obsesión primitiva, que tienen grados de correlación negativos en las tablas de referencia y son casi imposibles de localizar solo con medidas automatizadas.. 

##  Respecto a la herramienta InCode ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?

La principal fortaleza de InCode radica en su capacidad para instrumentar la detección de defectos de diseño basados específicamente en el catálogo de Martin Fowler, lo que permite un análisis muy alineado con la teoría de "_code smells_". No obstante, presenta debilidades operativas importantes, como la limitación técnica que nos impidió procesar proyectos de gran envergadura sin realizar una criba previa, lo que en nuestra experiencia con **Freeplane** supuso reducir el volumen de análisis de 23 a 10 defectos para poder centrarnos en una muestra manejable y funcional del código integral.  


## Respecto a la herramienta PMD ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?

PMD destaca como una fortaleza por ser el motor o backend de muchas herramientas de calidad continua y por su eficacia en el análisis estático para detectar el incumplimiento de reglas de programación en Java. Su debilidad principal en el contexto de esta práctica es que su catálogo estándar no define muchos de los defectos de diseño profundos explicados en la teoría, centrándose más en la detección de errores de implementación que en los problemas arquitectónicos complejos que sí cubren otras herramientas especializadas. 