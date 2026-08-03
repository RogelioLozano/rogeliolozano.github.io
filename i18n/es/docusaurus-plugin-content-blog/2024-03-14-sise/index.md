---
slug: Last-stack-used
title: Resumen de mi último proyecto de software
authors: [rogelio]
tags: [systems-design]
---

## Nombre del proyecto: Sistema de identidades y seguridad (SISE)

## ¿Qué?

Mi último proyecto consistió en el rediseño de un dashboard y un gestor de permisos de usuarios. Nuestro cliente era otro departamento dentro de la institución gubernamental que tenía una aplicación legacy y quería convertirla en una aplicación web.

## ¿Por qué?

El departamento externo requería una solución para mejorar su productividad y modernizar y elevar los estándares de seguridad, de modo que se garantizaran la confidencialidad e integridad de la información, además de mejorar la experiencia UI/UX.

## ¿Cómo?

Lideré el desarrollo técnico junto con otros dos desarrolladores y un diseñador. Al principio pensamos que sería directo, pero resultó que había muchos obstáculos burocráticos que no consideramos al inicio. Terminamos enfocándonos en encontrar los equipos correctos que gestionaban las conexiones necesarias y en probar la lógica para asegurar que el resultado del requerimiento de negocio fuera correcto para el nuevo sistema. Esto incrementó considerablemente el tiempo desde el desarrollo hasta el despliegue, pero se resolvió a pesar de no tener acceso a las mejores prácticas como usar DevOps para agilizar el ciclo de vida del desarrollo. Personalmente me dio mucha perspectiva sobre por qué es importante tener un equipo de DevOps consolidado, especialmente a medida que los productos maduran y requieren mucho más mantenimiento (monitoreo, métricas, logging, etc.).

Profundizando en lo técnico, la arquitectura fue una solución de tres capas: frontend, backend for frontend y capa de almacenamiento (base de datos estructurada). El diagrama a continuación muestra estas capas como las cajas del lado derecho, de izquierda a derecha en orden.

## Infraestructura y operaciones:

El usuario interactuaba indirectamente mediante un proxy inverso institucional (para facilitar el descubrimiento de nombres y evitar el tiempo de propagación de modificaciones en el DNS - cambios IP:nombre-de-dominio). También existía un servicio institucional de proveedor de identidad con el que nuestra aplicación se integró para proporcionar capacidades de inicio de sesión (autenticación) de forma transparente para los clientes usando sus credenciales, mejorando la experiencia UX. Esta integración fue implementada basándose en el protocolo OAuth2.0, flujo de código de autorización, para proporcionarnos un token de acceso y un token de actualización. Esta implementación de seguridad se integró para la gestión de sesiones y roles del dashboard.

Otra integración requerida fue para datos de empleados. Dada la falta de APIs privadas para consumir fácilmente esa información de sistemas de bases de datos legacy, decidimos consumirla mediante un patrón de diseño publicador-suscriptor. Ellos enviaban una nueva actualización de su vista de tabla y nosotros la consumíamos semanalmente.

También decidimos agilizar un proceso CI/CD para todo el sistema con la ayuda de otro equipo que estaba comenzando a implementar prácticas CI/CD y tenía la infraestructura requerida. La base de código se almacenaba en diferentes repositorios de GitLab y se usaron servidores de runners y registries para implementar el flujo CI/CD. Se usó SonarQube para el linting (análisis estático de código). Finalmente, dockerizamos las aplicaciones y desplegamos los contenedores en las capas correspondientes. De mi parte, el proceso involucró configuraciones de red, reuniones regulares con proveedores de nube externos, resolución de problemas, gestión de recursos y configuración. Así como la creación de **dockerfiles**, **docker-compose.yamls** y **gitlab-ci.yaml's**.

## Desarrollo del producto:

Desde la perspectiva de desarrollo, involucró el desarrollo de una aplicación web que consistía en diferentes submódulos (subsistemas). El stack utilizado fue:

- SvelteKit y TypeScript para el desarrollo UI/UX del frontend.
- ActixWeb y Rust para el API RESTful y el desarrollo del servidor.
- Starlette y Python para el servicio proxy.

Para obtener alto rendimiento y estabilidad optamos por usar Rust como lenguaje para desarrollar dos servicios web A y B. El Servicio A era una API RESTful que implementaba la lógica de negocio para el frontend y realizaba operaciones CRUD interactuando con la base de datos. El Servicio B también fue programado usando ActixWeb pero solo respondía peticiones POST que solicitaban información sobre cierto usuario y el servicio respondía basándose en la información almacenada en la base de datos sobre ese usuario si estaba autorizado o no para consultar la información requerida.

Por razones de auditoría (verificación), guardamos registro de todas las peticiones al sistema B, almacenando información de empleados que querían consultar información sobre usuarios en la base de datos.

El servicio web de Python se usó como proxy para mantener el soporte de los sistemas consumidores legacy. Esto se debe a que los sistemas legacy consultaban información mediante peticiones SOAP y XML. El servicio de Python proporcionaba la conversión y pasaba la petición convertida a JSON al nuevo sistema B.

Como parte de las actualizaciones de seguridad informática, se generó una nueva CA y la usamos para cifrar la comunicación entre los diferentes consumidores y el servicio mediante TLS, lo que requirió resolver el nombre de dominio del servicio DNS hacia la nueva dirección IP de la solución rediseñada.

Finalmente, el frontend fue implementado con la buena práctica de usar tanto renderizado del lado del servidor como del lado del cliente, para que los tiempos de carga sean reducidos y la experiencia general del usuario sea excelente. Lo diseñamos usando Figma e implementamos los componentes usando TailwindCSS, SkeletonUI para estilos y TypeScript con Svelte para reactividad y gestión de estado.

## Lecciones aprendidas

- ¡Es importante tener un equipo de DevOps sólido para apoyar productos maduros! Terminamos perdiendo mucho tiempo por obstáculos burocráticos.
- Al configurar un servicio detrás de un gateway de acceso, recuerda configurar correctamente las rutas detrás de las rutas protegidas.
- No generes casos de prueba para funcionalidades inciertas antes de que el cliente decida que las usará.
