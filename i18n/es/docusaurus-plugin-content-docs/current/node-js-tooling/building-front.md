---
sidebar_position: 3
---

# Construyendo el Frontend

Bloques conceptuales para construir una aplicación web a partir de 2024:

- **Interfaz de usuario**: cómo los usuarios consumirán e interactuarán con tu aplicación.
- **Enrutamiento**: cómo los usuarios navegarán entre las partes de tu aplicación.
- **Obtención de datos**: dónde viven los datos y cómo obtenerlos.
- **Renderizado**: cuándo y dónde ocurre el renderizado de contenido estático y dinámico.
- **Integraciones**: qué terceros se usan en la aplicación y cómo conectarse a ellos.
- **Infraestructura**: dónde despliegas, almacenas y ejecutas el código de tu aplicación (serverless, CDN, edge, etc.).
- **Experiencia del desarrollador**: la experiencia de tu equipo al construir y mantener la aplicación.

En el stack React + NextJS, React es una biblioteca que proporciona APIs, funciones y herramientas para crear interfaces de usuario interactivas. NextJS es un **framework** de React que proporciona los bloques de construcción para crear aplicaciones web.

Por framework entendemos que Next.js maneja las herramientas y la configuración necesarias para React, y proporciona estructura adicional, funcionalidades y optimizaciones para tus aplicaciones.

Un usuario va a un sitio web, el servidor envía al cliente (el navegador) un archivo HTML. El renderizado ocurre en el navegador cuando este construye el DOM con el archivo HTML.

## ¿Qué es el DOM?

Es una representación en forma de árbol del código HTML. Usando métodos del DOM, puedes actuar sobre la entrada del usuario y manipular el DOM en respuesta seleccionando, agregando, actualizando y eliminando elementos en la interfaz.

Puedo usar JavaScript para manipular el DOM y es muy poderoso pero verboso. Es una forma **imperativa** de programar para construir interfaces. React es una biblioteca **declarativa** para construir interfaces.

Como desarrollador, le dices al sistema **qué** quieres, en lugar de **cómo** lograrlo.

## React y JSX

- **react** es la biblioteca principal
- **react-dom** proporciona métodos específicos del DOM que permiten usar React con el DOM

En lugar de usar código verboso para describir cómo manipular el DOM en JavaScript, React permite describir qué quieres manipular usando una extensión de JavaScript llamada **JSX** que permite describir manipulaciones de la interfaz (agregar, actualizar) con sintaxis HTML tradicional.

Sin embargo, los navegadores no entienden JSX directamente, por lo que se usan herramientas de transformación/compilación como **Babel** para convertir el código JSX en JavaScript estándar.

Además de las siguientes tres reglas, JSX es casi como HTML.

## Las tres reglas de JSX

### 1. Retornar un único elemento raíz

Para retornar múltiples elementos desde un componente, envuélvelos con una única etiqueta padre.

Por ejemplo, usando un div:

```html
<div>
  <h1>Tareas de Hedy Lamarr</h1>
  <img src="https://i.imgur.com/yXOvdOSs.jpg" alt="Hedy Lamarr" class="photo" />
  <ul>
    <li>Inventar nuevos semáforos</li>
    <li>Ensayar una escena de película</li>
    <li>Mejorar la tecnología de espectro</li>
  </ul>
</div>
```

### 2. Cerrar todas las etiquetas

JSX requiere que todas las etiquetas se cierren explícitamente: `<img>` debe convertirse en `<img />` y las etiquetas que envuelven deben ser `<li></li>`.

### 3. camelCase ~~para~~ casi todo
