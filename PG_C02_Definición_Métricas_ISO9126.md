
| Medida 1 | Lenguajes de programación soportados |
|----------------------|--------------------------|
| Propósito            | Identificar y evaluar la compatibilidad de la herramienta de análisis estático, determinando cuántos lenguajes de programación soporta. |
| Método de aplicación | Revisar y consultar las especificaciones técnicas o documentación oficial de cada herramienta para identificar los lenguajes de programación compatibles. |
| Medición fórmula     | $X = \sum_{i=1}^{n} l_i$ donde $l_i = 1$ por cada lenguaje de programación soportado por la herramienta. |
| Interpretación       | Un mayor número indica una mayor versatilidad y soporte multipropósito de la herramienta. No obstante, aunque un volumen alto es positivo, para la elección final de la herramienta es condición necesaria que dentro de ese número se encuentre soportado el lenguaje específico de Java. |
| Tipo escala          | Absoluta, ya que se realiza un conteo directo de elementos. |
| Tipo medida          | Métrica de producto estática, ya que hace referencia a una característica propia del software. |
| Fuente de medición   | Documentación oficial de las herramientas software de análisis de código donde se encuentra el listado de lenguajes de programación soportados. |



| Medida 2 | Integración con repositorios de gestión de proyectos |
|----------------------|------------------------------------------|
| Propósito            | Identificar la capacidad de la herramienta de análisis estático para integrarse y automatizar la revisión de código directamente desde los repositorios de control de versiones. |
| Método de aplicación | Revisar las especificaciones técnicas o documentación oficial de cada herramienta para contabilizar las plataformas de repositorios con las que ofrece integración nativa. |
| Medición fórmula     | $X = \sum_{i=1}^{n} r_i$ donde $r_i = 1$ por cada plataforma de repositorio soportada por la herramienta. |
| Interpretación       | Un mayor número refleja una mayor facilidad para adaptarse a distintos flujos de trabajo y ecosistemas de diferentes equipos. No obstante, para la elección final es condición necesaria que la herramienta soporte la integración con GitHub, ya que la práctica exige evaluar un código disponible en dicha plataforma. |
| Tipo escala          | Absoluta, ya que se realiza un conteo directo de elementos (el número de plataformas soportadas). |
| Tipo medida          | Métrica de producto estática, ya que hace referencia a una característica propia del software. |
| Fuente de medición   | Documentación oficial o sección de características de las herramientas software de análisis de código donde se detallen las integraciones soportadas. |


| Nombre medida 3      | Tipo de despliegue (Independiente o Cloud) |
|----------------------|--------------------------------------------|
| Propósito            | Identificar y evaluar el modelo de distribución de la herramienta de análisis estático, determinando si requiere instalación local o si se consume directamente como servicio en la nube. |
| Método de aplicación | Revisar y consultar las especificaciones técnicas o la documentación oficial de cada herramienta para clasificar las opciones de alojamiento e instalación que ofrece. |
| Medición fórmula     | Asignación categórica: $X \in \{\text{Independiente}, \text{Cloud}, \text{Ambas}\}$ dependiendo de los modos de distribución soportados por la herramienta. |
| Interpretación       | El valor obtenido orienta sobre los requisitos de infraestructura. Una herramienta "Cloud" facilita la puesta en marcha rápida sin mantenimiento de servidores, mientras que una herramienta "Independiente" garantiza un control absoluto sobre la privacidad del código fuente (ideal para proyectos altamente confidenciales). |
| Tipo escala          | Nominal, ya que se trata de clasificar la herramienta mediante etiquetas o categorías donde el orden matemático no es significativo. |
| Tipo medida          | Métrica de producto estática, ya que hace referencia a una característica propia de la arquitectura del software. |
| Fuente de medición   | Documentación oficial de las herramientas software de análisis de código, típicamente ubicada en las secciones de instalación, arquitectura o descripción de planes y servicios. |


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

| Nombre medida 7     | Exportación de Resultados						  |
|----------------------|--------------------------|
| Propósito            |Evaluar la capacidad de la herramienta para exportar datos, determinando a cuántos formatos distintos se pueden descargar los resultados.                        |
| Método de aplicación |Revisar y consultar las especificaciones técnicas o la interfaz de la herramienta para identificar las opciones de exportación disponibles.                          |
| Medición fórmula     |X=por∑ i=1 n ​ fi donde fi es 1 cada formato de exportación de resultados soportado por la herramienta.                    |
| Interpretación       |Un mayor número indica una mayor facilidad para integrar los resultados de calidad en otros sistemas o generar informes documentales.                          |
| Tipo escala          |Absoluta, ya que se realiza un conteo directo de elementos.                          |
| Tipo medida          |X = INT UN NUMERO ENTERO.                           |
| Fuente de medición   |Documentación oficial de las herramientas o menú de reportes de la propia aplicación de análisis.    

| Nombre medida 8     | Número de indicadores gráficos
|----------------------|--------------------------|
| Propósito            |Identificar y cuantificar la variedad de representaciones visuales que ofrece la herramienta para el control de la calidad.                          |
| Método de aplicación |Contar el número de indicadores gráficos distintos disponibles en el panel de control tras realizar un análisis.                          |
| Medición fórmula     |X= número de indicadores gráficos diferentes presentes                         |
| Interpretación       |Un mayor número indica que la herramienta facilita una mejor monitorización visual del estado del proyecto y de las métricas de código                          |
| Tipo escala          |Absoluta, ya que se realiza un conteo directo de elementos.                          |
| Tipo medida          |x= int Es un número entero.                           |
| Fuente de medición   |Interfaz de resultados y panel de control de la herramienta de análisis.                          |

| Nombre medida 9     | Analiza la deuda técnica
|----------------------|--------------------------|
| Propósito            |Comprobar si la herramienta identifica y calcula la métrica específica de la deuda técnica en el código fuente                          |
| Método de aplicación |Revisar las especificaciones técnicas o los resultados del análisis del repositorio para identificar si la métrica de deuda técnica está implementada                          |
| Medición fórmula     |si es 1 es decir true entonces analiza la deuda tecnica por el contrario si es 0 es decir false, no se analiza.                           |
| Interpretación       |El valor ideal es 1. Indica que la herramienta proporciona información valiosa sobre el esfuerzo necesario para corregir los defectos de calidad en el software                          |
| Tipo escala          |Nominal puede ser o si(true) o no (false).                          |
| Tipo medida          |Boolean true o false 1 o 0, si o no.                          |
| Fuente de medición   |Documentación oficial de las herramientas o resultados extraídos en el panel principal.                          |

| Nombre medida 10     | Gestión de revisiones manuales y falsos positivos
|----------------------|--------------------------|
| Propósito            |Evaluar si la herramienta permite la intervención humana para validar hallazgos, marcar falsos positivos o cambiar el estado de las incidencias detectadas.                          |
| Método de aplicación |Exploración de la interfaz de resultados y la documentación para verificar la existencia de opciones de flujo de trabajo (workflow) sobre las incidencias.                          |
| Medición fórmula     |Si es 1 (true) indica falsos positivos y sino, es 0 (false).                           |
| Interpretación       |El valor 1 es esencial para evitar que el ruido de alertas irrelevantes afecte a la productividad del equipo y para refinar la precisión del análisis con el tiempo.                          |
| Tipo escala          |Nominal, basada en la presencia o ausencia de la funcionalidad.                          |
| Tipo medida          |Boolean true o false 1 o 0, si o no.                          |
| Fuente de medición   |Panel de gestión de incidencias (Issues) de la herramienta y manual de usuario sobre gestión de flujo de trabajo.                          |

| Nombre medida 11     | Tipo de Licencia de la Aplicación
|----------------------|--------------------------|
| Propósito            |Identificar el modelo legal y económico de la herramienta para determinar costes asociados y restricciones de uso o modificación del software.                          |
| Método de aplicación |Consultar la sección legal, de precios o el repositorio de la herramienta para clasificar su esquema de licenciamiento.                          |
| Medición fórmula     |Clasificación según el modelo: Open Source, De pago o Mixta.                           |
| Interpretación       |Determina la viabilidad económica del proyecto. Las licencias "Open Source" permiten mayor transparencia y ahorro, mientras que las "de pago" suelen ofrecer soporte técnico garantizado y funciones avanzadas.                          |
| Tipo escala          |Nominal, ya que clasifica la herramienta en categorías legales y comerciales sin un orden numérico intrínseco.                          |
| Tipo medida          |Categórica, atendiendo al tipo de licencia                          |
| Fuente de medición   |Documentación oficial, sección de "Pricing" (precios) o archivo de licencia (LICENSE) en el repositorio oficial de la herramienta.                          |