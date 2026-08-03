---
sidebar_position: 1
---

# Conceptos de CI/CD

Los pilares son:

- Automatización de pull requests
- Automatización de despliegues
- Gestión del rendimiento de aplicaciones (APM)

Herramientas útiles para la experiencia de desarrollo: Skaffold, Minikube -Kubernetes-

El objetivo de un Ingeniero DevOps es ayudar a que las propuestas de cambio de los desarrolladores sean revisadas y fusionadas dentro de las 24 horas posteriores a cuando se realizan. Recuerdo que cuando trabajé en el SAT, muchos problemas como desarrollador se debían al "proceso especial" requerido para modificar una base de código u otras tareas. Eso significa que los desarrolladores no se atascan en procesos burocráticos, no hay puertas especiales que tengan que descubrir.

**Las metodologías y la ingeniería CI/CD son más importantes a medida que el producto madura.**

La automatización de pull requests y despliegues ayuda a los desarrolladores a poder agregar funcionalidades, corregir errores o implementar un subsistema completamente nuevo sin tener que pedir permiso a todos en la empresa.

La Gestión del Rendimiento de Aplicaciones consiste en revisar:

- **Métricas**: mediciones numéricas de indicadores clave en producción
- **Logging**: descripciones textuales de lo que ocurre durante el procesamiento
- **Monitoreo**: utilizar métricas y logs para convertirlos en indicadores de salud
- **Alertas**: si el monitoreo detecta un problema, notifica al desarrollador

**La integración continua** (CI) es la práctica de desarrollo de software que integra cambios de muchos desarrolladores en una única base de código o proyecto.

Generalmente involucra pruebas **TDD** para diferentes tipos de pruebas como pruebas unitarias, pruebas de integración, pruebas de extremo a extremo, etc. Al exigir que todas las pull/merge requests pasen por estas pruebas antes de llegar a producción, aumentamos la confianza de que la nueva funcionalidad añadida no rompa partes importantes de la aplicación. Esto ayuda a garantizar que el producto sea estable y, en última instancia, contribuye a reducir la tasa de abandono.

Otra parte involucra el **Linting**, que consiste en revisar el estilo de código, el formato y el análisis estático de código para detectar errores automáticamente. El linting es parte de la práctica de CI.
Una herramienta popular de análisis estático es **SonarQube**.

Para la parte de CD, consideramos lo siguiente:

- **Autoescalado y/o serverless**: concepto que implica proporcionar más recursos cuando sea necesario a una aplicación en producción. Por ejemplo, durante un pico de solicitudes, escalamos el servicio proporcionándole más recursos. Serverless es lo mismo pero en el orden de milisegundos, generalmente para cosas que no requieren estado (stateless).

- **Descubrimiento de servicios**: Cuando se usan múltiples microservicios o necesitamos un despliegue sin tiempo de inactividad (zero-downtime), usamos descubrimiento de servicios.

La idea del **despliegue sin tiempo de inactividad** es simple:

1. Iniciar una nueva versión del backend y frontend.
2. Esperar hasta que la nueva versión esté lista, luego redirigir el tráfico hacia ella.
3. Apagar la versión antigua del backend y frontend.

Si nuestro despliegue en caliente necesita actualizar las direcciones IP en el DNS, eso sería una mala señal. El DNS es lento en propagarse; los usuarios en otros países podrían tardar días en ver la nueva IP.

La solución es agregar un servidor web que actúe como **Gateway** para el frontend y el backend. Podríamos cambiar a dónde apunta sin modificar la configuración del DNS. Estos servidores web se llaman **Proxies Inversos** y son cruciales para configurar despliegues sin tiempo de inactividad y para el descubrimiento de servicios.
