---
sidebar_position: 1
---

# Herramientas Modernas

Esto llevará un registro de las relaciones e interacciones entre las herramientas de un ecosistema de herramientas modernas en constante evolución que usaré.

## Mis opciones actuales de Stack

- (TailwindCSS + daisyUI) o Bootstrap: Para...

- Skeleton opcional: Para...

- PostCSS + SCSS: Para...

- SvelteKit o NextJS: Para...

- Vite: Para...

## Las herramientas del lado del cliente se clasifican ampliamente en tres categorías.

### Herramientas usadas durante el desarrollo de código

Formateadores de código ([Prettier](https://prettier.io/) tiene plugins para otros lenguajes además de JavaScript), herramientas de linting ([ESLint](https://eslint.org/) para JavaScript, por ejemplo), control de código fuente (git) y empaquetadores/bundlers que preparan el código para entornos de producción, por ejemplo mediante "tree-shaking" para asegurar que solo las partes del código que realmente se usan lleguen al código de producción final, o "minificación" para eliminar todos los espacios en blanco y hacer el código tan pequeño como sea posible antes de subirlo al servidor (Parcel, Webpack, [Vite](https://vitejs.dev/)). Vite, por ejemplo, usa rollup.js como empaquetador de módulos.

### Herramientas de transformación

Transforman el código de alguna manera. Generalmente convierten un lenguaje intermedio en JavaScript (o CSS u otra cosa, dependiendo del caso) que un navegador pueda entender. Aquí encontramos herramientas como **TypeScript**, **Babel** y **PostCSS**.

Babel y PostCSS permiten usar la versión más reciente o requerida de JavaScript y CSS respectivamente, mientras que el código transformado resultante es más compatible con los navegadores (código que funciona en navegadores más antiguos).

TypeScript, React y Svelte son extensiones del lenguaje JavaScript que ofrecen funcionalidades ampliadas mediante sintaxis personalizada sobre el JS estándar. Sass/SCSS hace lo mismo pero para CSS.

### Post-desarrollo

Pruebas y despliegue; herramientas que se usan después de escribir el código. Herramientas de pruebas, CI/CD, herramientas de despliegue como [Netlify](https://www.netlify.com/) y [Vercel](https://vercel.com/).
