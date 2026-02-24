## Reflexiones y Métricas del Proceso
A continuación, se responden las preguntas de reflexión:

**¿Se ha realizado trabajo en equipo?** 

Sí, el desarrollo de esta práctica se ha llevado a cabo de forma colaborativa. Inicialmente, se elaboró un plan de pruebas en el que definimos los casos a implementar y procedimos a distribuirlos equitativamente entre los integrantes del equipo, de forma que cada todos los miembros participaran activamente en la aportación de código de Test. Cabe destacar que la persona que asumió el rol de repoadmin ha tenido una carga de trabajo ligeramente superior, al ser el responsable de la preparación y configuración inicial del entorno, hecho que queda evidenciado en su mayor volumen de commits.
> **Evidencia:** [Enlace a la gráfica de Contributors de GitHub](https://github.com/DAAS26-P-A/poolobject/graphs/contributors)

**¿Tiene calidad el conjunto de pruebas disponibles?** 

El conjunto de pruebas podriamos decir que es de alta calidad, ya que se han implementado 5 casos de prueba independientes que evalúan tanto los casos validos, como los casos límite (lanzamiento de excepciónes) de la clase ReusablePool y como conseuencia de ello, según los reportes de Codecov, hemos alcanzado el 100% de cobertura.
> **Evidencia:** [Enlace al reporte de Codecov.io](https://codecov.io/github/DAAS26-P-A/poolobject)

**¿Cuál es el esfuerzo invertido en realizar la actividad?** 

Para medir de forma objetiva el esfuerzo invertido en realizar la actividad, hemos utilizado la herramienta de control de tiempo Clockify. Esta aplicación nos ha permitido registrar y cuantificar con precisión el número de horas dedicadas por cada integrante a las diferentes fases de la práctica, obteniendo como resultado que hemos invertido un aproximado de 4 horas de esfuerzo conjunto.

> **Evidencia:** [Enlace al reporte de Clockify](https://app.clockify.me/shared/699d5806a5cdf990f0b888c7)

**¿Cuál es el número de fallos encontrados en el código original?** 

Aunque nuestra batería de pruebas alcanza el 100% de cobertura y los tests diseñados pasan exitosamente, como consecuencia de esta misma pregunta supusimos que existian fallos en el codigo original. Despues de preguntar a una IA junto al codigo completo nos advirtio de la existencia de 3 fallos de diseño y robustez. Estos defectos son los siguientes:

* **Infracción de la restricción de tamaño:** El método `releaseReusable` acepta objetos Reusable ajenos al pool, lo que permite que la estructura crezca indefinidamente, rompiendo la restricción original de tamaño máximo (por ejemplo, el límite de 2 instancias).
* **Vulnerabilidad ante valores nulos:** El método `releaseReusable` no realiza validaciones y permite la introducción de valores null lo que deja al pool en un estado inválido, provocando que una futura llamada a `acquireReusable` devuelva null y pueda desencadenar en un error.
* **Falta de seguridad en concurrencia:** La implementación del patrón Singleton y las operaciones del pool no están sincronizadas lo que hace que un entorno multihilo, la falta de atomicidad en estas operaciones compuestas generaría condiciones de carrera y comportamientos inconsistentes.

> **Evidencia:** [Enlace al fichero ReusablePool](https://github.com/DAAS26-P-A/poolobject/blob/master/src/main/java/ubu/gii/dass/c01/ReusablePool.java)

**¿El proceso de integración continua realizado ha sido de calidad?** 

Sí, el proceso de Integración Continua (CI), configurado mediante GitHub Actions y Codecov, ha demostrado ser de alta calidad. En primer lugar, se han aplicado buenas prácticas de seguridad al no exponer públicamente el token de Codecov, gestionándolo de forma segura a través de los secrets del repositorio. En segundo lugar, el pipeline se ha ejecutado de forma correcta y estable tras cada push realizado sobre la rama principal (Master), logrando completar exitosamente la compilación (build) y el envío de los informes de cobertura.

> **Evidencia:** [Enlace a la pestaña Actions del repositorio](https://github.com/DAAS26-P-A/poolobject/actions)
>> **Evidencia:** [Enlace a la pestaña Build donde se observa el envio correcto de informe de cobertura a CodeCov](https://github.com/DAAS26-P-A/poolobject/actions/runs/22267506796/job/64416329911)

## Conclusiones
Como conclusion de esta practica hemos comprobado la importancia de medir tanto el producto (calidad del código a través de la métrica de cobertura) como el proceso (esfuerzo del equipo e integración mediante repositorios compartidos).

La aplicación de métricas de código (100% de cobertura) garantiza que todas las bifurcaciones y sentencias críticas han sido ejecutadas al menos una vez, mitigando riesgos de fallo en fases de producción. Por otro lado, la monitorización del proceso a través de pipelines de CI nos ha permitido medir la calidad del trabajo en equipo, obteniendo un feedback inmediato sobre si nuestros commits aportaban valor sin romper la funcionalidad existente o empeorando la calidad global del sistema.