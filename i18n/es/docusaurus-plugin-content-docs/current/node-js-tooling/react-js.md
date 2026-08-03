---
sidebar_position: 3
---

# Construyendo interfaces con React

Conceptos fundamentales de React. Hay tres conceptos centrales de React que necesitas conocer para empezar a construir aplicaciones. Estos son:

- Componentes
- Props
- Estado

**Los Componentes** son una aplicación del principio de modularización que permite definir partes del código con menor acoplamiento que, cuando se ensamblan, pueden representar interfaces de usuario más complejas. ¡Así podemos actualizar, agregar o eliminar elementos dentro de los componentes sin alterar las otras partes! (por supuesto, esto es solo modularización flexible).

En un contexto más general que React, la modularización flexible es el esfuerzo por proporcionar modularización entre módulos/componentes pero dentro de la misma máquina/programa. (Los módulos aún podrían compartir acceso a memoria y el código de instrucciones ensambladas es el mismo para ambos, por lo que posibles errores de ejecución en el Módulo A pueden modificar partes del código en el módulo B, ¡incluso cuando el código fuente los define por separado! ¡Incluso en diferentes paquetes o bibliotecas si finalmente se enlazan para usarse en el binario de producción final!).

Los Componentes en React son funciones de JavaScript que retornan **elementos de interfaz**.

https://react.dev/learn/your-first-component

En una aplicación React, cada pieza de la interfaz es un componente y los componentes son funciones JavaScript regulares, excepto que sus nombres siempre comienzan con mayúscula y retornan marcado JSX.

**Props**

Se usan para pasar datos a los componentes de padre a hijo.

https://nextjs.org/learn/react-foundations/displaying-data-with-props

**Estado**
Usamos el estado y los manejadores de eventos para agregar interactividad con React. React tiene un conjunto de funciones llamadas **hooks** que permiten agregar estado a los componentes. El estado es información en la interfaz que cambia con el tiempo, generalmente desencadenada por la interacción del usuario.
