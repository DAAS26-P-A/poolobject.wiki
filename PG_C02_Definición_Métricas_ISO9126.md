
| Medida 1 | Lenguajes de programación soportados |
|----------------------|--------------------------|
| Propósito            | Identificar y evaluar la compatibilidad de la herramienta de análisis estático, determinando cuántos lenguajes de programación soporta. |
| Método de aplicación | Revisar y consultar las especificaciones técnicas o documentación oficial de cada herramienta para identificar los lenguajes de programación compatibles. |
| Medición fórmula     | $X = \sum_{i=1}^{n} l_i$ donde $l_i = 1$ por cada lenguaje de programación soportado por la herramienta. |
| Interpretación       | Un mayor número indica una mayor versatilidad y soporte multipropósito de la herramienta. No obstante, aunque un volumen alto es positivo, para la elección final de la herramienta es condición necesaria que dentro de ese número se encuentre soportado el lenguaje específico de Java. |
| Tipo escala          | Absoluta, ya que se realiza un conteo directo de elementos. |
| Tipo medida          | Métrica de producto estática, ya que hace referencia a una característica propia del software. |
| Fuente de medición   | Documentación oficial de las herramientas software de análisis de código donde se encuentra el listado de lenguajes de programación soportados. |



| Medida 2 | Integración con repositorios de gestión de proyectos|
|----------------------|-----------------------------------------|
| Propósito            | Identificar la capacidad de la herramienta de análisis estático para integrarse y automatizar la revisión de código directamente desde los repositorios de control de versiones. |
| Método de aplicación | Revisar las especificaciones técnicas o documentación oficial de cada herramienta para contabilizar las plataformas de repositorios con las que ofrece integración nativa. |
| Medición fórmula     | $X = \sum_{i=1}^{n} r_i$ donde $r_i = 1$ por cada plataforma de repositorio soportada por la herramienta. |
| Interpretación       | Un mayor número refleja una mayor facilidad para adaptarse a distintos flujos de trabajo y ecosistemas de diferentes equipos. No obstante, para la elección final es condición necesaria que la herramienta soporte la integración con GitHub, ya que la práctica exige evaluar un código disponible en dicha plataforma. |
| Tipo escala          | Absoluta, ya que se realiza un conteo directo de elementos (el número de plataformas soportadas). |
| Tipo medida          | Métrica de producto estática, ya que hace referencia a una característica propia del software. |
| Fuente de medición   | Documentación oficial o sección de características de las herramientas software de análisis de código donde se detallen las integraciones soportadas. |


| Nombre medida 3      | 						  |
|----------------------|--------------------------|
| Propósito            |                          |
| Método de aplicación |                          |
| Medición fórmula     |                          |
| Interpretación       |                          |
| Tipo escala          |                          |
| Tipo medida          |                          |
| Fuente de medición   |                          |


| Nombre medida 4      |Capacidad de Análisis de Métricas 						  |
|----------------------|--------------------------|
| Propósito            |Amplitud de Análisis de Métricas de Código                          |
| Método de aplicación |Determinar la capacidad técnica de la herramienta para extraer diferentes indicadores de calidad y cantidad del código fuente.                          |
| Medición fórmula     |Inspección de la documentación técnica y del panel de control de la herramienta.                          |
| Interpretación       |$X = \sum \text{métricas detectadas (LOC, Bugs, Smells, Coverage, Duplications...)}$                          |
| Tipo escala          |Absoluta, se trata de un conteo de elementos individuales.                          |
| Tipo medida          |Directa, se cuenta el número de métricas disponibles sin depender de otras variables externas.                          |
| Fuente de medición   |Documentación de la herramienta evaluada y resultados del análisis del repositorio en GitHub.                          |


| Nombre medida 5      |Índice de Cobertura de Características de Calidad 						  |
|----------------------|--------------------------|
| Propósito            |Evaluar el alcance de la herramienta en términos de los atributos de calidad del software que es capaz de analizar.                          |
| Método de aplicación |Revisión de las issues que la herramienta organiza en su interfaz tras analizar el repositorio poolobject.                          |
| Medición fórmula     |$X = \text{Número de características de calidad distintas identificadas en el informe}$                          |
| Interpretación       |Un valor más alto indica una herramienta de análisis más integral, alineada con modelos de calidad estándar.                          |
| Tipo escala          |Absoluta.                          |
| Tipo medida          |Directa.                          |
| Fuente de medición   |Interfaz de resultados de la herramienta seleccionada y su documentación oficial.                          |


| Nombre medida 6      |Nivel de Flexibilidad en Reglas de Calidad 						  |
|----------------------|--------------------------|
| Propósito            |Evaluar si la herramienta permite activar, desactivar o modificar los criterios que disparan una alerta de calidad.                          |
| Método de aplicación |Exploración del menú de configuración para verificar si el usuario puede editar los parámetros.                          |
| Medición fórmula     |Medida cualitativa mediante escala ordinal:<br>0: No permite cambios.<br>1: Permite activar/desactivar reglas predefinidas.<br>2: Permite modificar parámetros de reglas existentes.<br>3: Permite crear reglas personalizadas.                          |
| Interpretación       |Un valor de 2 o 3 indica que la herramienta es apta para procesos de ingeniería avanzada donde se requieren estándares específicos de la empresa.                          |
| Tipo escala          |Ordinal, los valores representan un orden de mayor a menor flexibilidad.                         |
| Tipo medida          |Directa.                          |
| Fuente de medición   |Menú de ajustes de la herramienta y documentación sobre personalización de perfiles de calidad.                          |

| Nombre medida 7     | 						  |
|----------------------|--------------------------|
| Propósito            |                          |
| Método de aplicación |                          |
| Medición fórmula     |                          |
| Interpretación       |                          |
| Tipo escala          |                          |
| Tipo medida          |                          |
| Fuente de medición   |                          |