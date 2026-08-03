---
slug: Solving-logical-problems
title: Métodos mentales para resolver problemas
authors: [rogelio]
tags: [mental methods]
---

Para comenzar con calma, compartiré ideas que considero importantes tener en mente cuando se buscan contraejemplos y se descartan rápidamente conjeturas que no llevarán a ningún lado al resolver problemas lógico-constructivos difíciles. Casi cualquier persona inconscientemente piensa en dos o tres de estos enfoques, pero quería tener un recordatorio de estos métodos de pensamiento.

- **Piensa en pequeño** – Comienza con ejemplos pequeños porque son más fáciles de construir y razonar, y te permiten captar las ideas fundamentales que están en la estructura central del problema.

- **Piensa exhaustivamente** – Generalmente solo hay un número pequeño de instancias posibles para el primer valor no trivial de n. Por ejemplo, solo hay tres formas distintas en que dos intervalos en una línea pueden aparecer: como intervalos disjuntos, como intervalos superpuestos y como intervalos correctamente anidados, uno dentro del otro. Todos los casos de tres intervalos pueden construirse sistemáticamente agregando un tercer segmento de cada forma posible a estas tres instancias.

- **Busca la debilidad** – Si un algoritmo propuesto tiene la forma "siempre toma el más grande" (mejor conocido como algoritmo voraz), piensa en por qué eso podría ser lo incorrecto.

- **Busca el empate** – Una forma ingeniosa de romper una heurística voraz es proporcionar instancias donde todo es del mismo tamaño. De repente la heurística no tiene nada en qué basar su decisión y quizás tiene la libertad de devolver algo subóptimo como respuesta.

- **Busca los extremos** – Muchos contraejemplos son mezclas de enorme y diminuto, izquierda y derecha, pocos y muchos, cercano y lejano. Generalmente es más fácil verificar o razonar sobre ejemplos extremos que sobre los más intermedios.

- **Divide y vencerás** – Un modelo mental clásico para abordar problemas que pueden dividirse en subproblemas de menor tamaño de datos. La estructura resultante después de aplicar el método suele ser un árbol recursivo donde cada nodo tiene el subproblema de menor tamaño de datos. Un ejemplo clásico es MergeSort (con una complejidad de tiempo de ejecución O(n log n)).

- **Determina lo que vas a hacer.** Establece una mentalidad clara y decidida sobre lo que estás a punto de hacer. Cuál es tu propósito. Fija esa idea claramente en tu mente para poder usar tu energía completamente en esa tarea. No permitas que múltiples "hilos" de pensamiento empiecen a dispersarse por tu cabeza. De lo contrario, no podrás concentrarte y pensar profundamente para resolver problemas difíciles.

- **Si te sientes cansado o distraído.** Intenta dar un paseo corto o escuchar música con atención. Pero solo realiza esa actividad. No hagas otra cosa al mismo tiempo; de lo contrario no tendrá ninguna utilidad.
