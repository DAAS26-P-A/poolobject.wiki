El proyecto objeto de estudio en esta práctica es [Freeplane](https://github.com/freeplane/freeplane), una robusta aplicación de código abierto desarrollada en Java y alojada en repositorios públicos, diseñada para facilitar el pensamiento visual y la gestión de información mediante mapas mentales. La elección de este software responde a una decisión conjunta tomada en el aula, cumpliendo con los criterios técnicos de madurez del código, uso de un sistema de control de versiones Git y una arquitectura orientada a objetos lo suficientemente compleja para realizar un análisis de calidad significativo.


## Metodología y Herramientas de Análisis
Con el propósito de evaluar la facilidad de mantenimiento como atributo clave de calidad software, se ha procedido a la extracción del código fuente para someterlo a un proceso de detección de defectos de diseño. Para este fin, se han integrado en el entorno de desarrollo Eclipse herramientas especializadas de análisis estático como ****PMD**** e ****InCode****. Estas herramientas permiten identificar incumplimientos de reglas y detectar "__bad smells__" basados en el catálogo de Martin Fowler, facilitando la localización de entidades de código con medidas anómalas o estructuras de diseño deficientes.


## División de Trabajo y Enfoque del Grupo
Tras la división estratégica del proyecto realizada en el aula entre los diferentes grupos de prácticas, nuestro equipo se ha especializado en la categoría de defectos conocida como __Data Class__ (Clases de Datos). Nuestro objetivo específico no es simplemente cuantificar defectos, sino localizar representantes claros de esta categoría dentro del ecosistema de ****Freeplane****, analizando la relación entre métricas como el peso de los métodos (__WMC__), el número de atributos (__NOA__) y la cohesión (__LCOM__) para validar si las clases detectadas actúan únicamente como contenedores de datos sin comportamiento lógico.

## Limitaciones Técnicas y Refinamiento del Análisis
Durante el desarrollo de la práctica, el análisis se ha visto condicionado por la limitación técnica de la herramienta **InCode**, la cual restringe el procesamiento a proyectos con menos de 100,000 líneas de código. Debido a esta restricción y tras realizar un primer escaneo exhaustivo del sistema, nuestro grupo llevó a cabo un proceso de filtrado crítico para asegurar la manejabilidad del estudio.

Como resultado de esta criba inicial, logramos reducir el volumen de hallazgos de 23 defectos detectados originalmente a una selección final de 10 instancias de "_Data Class_". Este ajuste nos ha permitido realizar un análisis mucho más riguroso y centrado en el código integral y funcional de Freeplane, obviando aquellas partes del proyecto que presentan un estado correcto o que, por su naturaleza, no requieren de una revisión prioritaria.


## División de Trabajo y Enfoque del Grupo
Tras la división estratégica del proyecto realizada en el aula entre los diferentes grupos de prácticas, nuestro equipo se ha especializado en la categoría de defectos conocida como __Data Class__ (Clases de Datos). Nuestro objetivo específico no es simplemente cuantificar defectos, sino localizar representantes claros de esta categoría dentro del ecosistema de ****Freeplane****, analizando la relación entre métricas como el peso de los métodos (__WMC__), el número de atributos (__NOA__) y la cohesión (__LCOM__) para validar si las clases detectadas actúan únicamente como contenedores de datos sin comportamiento lógico.


## Resumen del Repositorio
El repositorio de **Freeplane** ofrece un entorno de pruebas ideal debido a su gran volumen de entidades de código y su gestión de nodos y estilos. Al ser un proyecto con un estado de desarrollo estable, permite estudiar cómo defectos de diseño como las __Data Class__ pueden persistir en el tiempo y cómo el uso de métricas e intervalos ayuda a los desarrolladores a discernir entre una estructura necesaria (como un DTO) y un defecto de diseño que comprometa la mantenibilidad futura del sistema.