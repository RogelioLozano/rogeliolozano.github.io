---
slug: ninja-js
title: Dominando los conceptos ninja de JavaScript
authors: [rogelio]
tags: [developing]
---

## ¿Por qué JavaScript?

JavaScript se ha convertido en la lengua franca del navegador. Como tal, aprenderlo puede descubrir habilidades poderosas para entender nuevos frameworks, herramientas o sistemas escritos para el navegador, ¡y también para poder escribir el mío propio algún día!

Con ese fin, es prioritario entender cómo funciona el navegador.

## Modelos de ejecución del navegador web

El navegador es un tema bastante amplio => Principio principal para comenzar:

## Ciclo de vida de una aplicación web del lado del cliente

Consiste en dos fases:

1. **Construcción de la página**: El DOM (Document Object Model) se construye a partir del lenguaje de marcado HTML. Los elementos del árbol DOM se crean y renderizan en el navegador y se muestran en la página web. El estilo CSS y el código JS también se cargan y, si hay bloques de código JS, influyen en el estado de la aplicación del lado del cliente y pueden crear, alterar o modificar prácticamente cualquier cosa relacionada con los elementos del DOM, como crear nuevos nodos y registrar manejadores de eventos para ciertas acciones como interacciones del usuario o eventos del lado del servidor. Durante esta fase, la ejecución del navegador puede alternar entre renderizar el DOM y ejecutar código JavaScript. ¡Por eso JS es increíblemente útil para el desarrollo web!
2. **Manejo de eventos**: Una vez que el paso uno termina, comienza la fase de manejo de eventos. Consiste en escuchar eventos almacenados en una Cola de Eventos despachados en orden FIFO por sus correspondientes listeners de eventos registrados en la fase anterior. Este bucle sigue escuchando nuevos eventos agregados a la Cola y manejándolos mediante los manejadores de eventos; solo termina cuando la página se cierra o cuando se carga una nueva.

Los navegadores (como Chrome, Safari, Mozilla) tienen un **modelo de ejecución de un solo hilo**, lo que significa que solo puede estar activo un flujo de ejecución a la vez.

Ahora que sabemos más sobre el contexto de ejecución de los programas JS, avancemos a conocer JS y su importancia.

## Paradigma de programación funcional de JavaScript

El paradigma funcional de JS es clave para aprovechar sus capacidades más poderosas al desarrollar programas. Las funciones JS son ciudadanos de primera clase del lenguaje, lo que significa que pueden usarse en cualquier lugar donde se use un objeto. Pueden definirse como expresiones literales o instrucciones individuales. Estas expresiones de función pueden pasarse como parámetros, asignarse a variables, retornarse desde otras funciones o métodos, y más.

**-------> La clave a tener en mente es**: _la flexibilidad de usar funciones de JS permite realizar cambios ingeniosos a lo largo de toda la base de código, declarando, instanciando y en suma usando bloques de código encapsulados que definen verbos (acciones de mayor nivel de abstracción) cuando los necesitamos; fomentando la modularización, la reutilización y el mantenimiento._

Referencias:

- Secrets Of The Javascript Ninja. John Resig y Bear Bibeault. Manning Publications. Diciembre 2012.
