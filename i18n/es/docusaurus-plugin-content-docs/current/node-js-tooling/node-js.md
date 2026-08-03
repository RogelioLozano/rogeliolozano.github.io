---
sidebar_position: 2
---

# Node.js

Básicamente, [Node.js](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs) es un entorno de ejecución de JavaScript que sirve a los desarrolladores como ejecutor local de código JavaScript. JavaScript fue diseñado para ejecutarse en el contexto de un navegador. Node.js se usa en lugar del navegador para el desarrollo local.

### Cadena de herramientas en macOS

Primero, instala Node.js desde el sitio oficial. Instalar Node.js incluye npm. [npm](https://www.npmjs.com/) es un gestor de paquetes para paquetes de JavaScript. Un gestor de paquetes es exactamente lo que parece: una utilidad de línea de comandos para **gestionar** paquetes (dependencias en un proyecto) tanto para desarrollo como para producción, de modo que la información requerida para replicar el proyecto sea más fácil de mantener. Otros gestores de paquetes son [yarn](https://yarnpkg.com/), pnpm y bun. La diferencia es que se enfocan en distintos factores, pero básicamente hacen lo mismo. Una utilidad de línea de comandos común y útil es el paquete [npx](https://www.npmjs.com/package/npx). Es un ejecutor de binarios de paquetes que usará versiones instaladas localmente o descargará y ejecutará temporalmente el binario del paquete dado.

El uso real de npx generalmente es para crear proyectos desde plantillas (scaffolding) usando la versión más reciente del paquete de scaffolding; al usar npx en lugar de npm u otros, nos aseguramos de que se use la versión más reciente cuando se ejecuta en un directorio nuevo.

Instalé [n](https://www.npmjs.com/package/n), un gestor de versiones de Node.js.
