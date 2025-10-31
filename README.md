# Proyecto: Calculadora con Patrón Composite

Este es otro proyecto en Java para practicar el **Patrón de Diseño Composite**, pero esta vez aplicado a operaciones matemáticas.

## El Problema

La idea era poder armar expresiones matemáticas complejas que se puedan "anidar", como por ejemplo: `(10 + 5) * (3 - 1)`.

El problema es que una operación (como una `Multiplicacion`) puede tener como hijos a dos números simples (ej: `5 * 3`), o a *otras operaciones* (como en el ejemplo de arriba).

## La Solución (Composite)

Esta estructura de árbol es perfecta para el patrón Composite. Permite tratar a un `Numero` (un objeto simple, la "hoja") y a una `Operacion` (un objeto compuesto, como `Suma`) de la misma manera.

Todas las clases implementan la interfaz `Operacion` y tienen un método `calcular()`.

* **La Hoja (`Numero`):** Si le pedís `calcular()`, simplemente devuelve su propio valor.
* **El Compuesto (`Suma`, `Resta`, etc.):** Si le pedís `calcular()`, primero le pide `calcular()` a sus dos "hijos" (el de la izquierda y el de la derecha) y después aplica su propia lógica (los suma, los resta, etc.).

De esta forma, podés armar un árbol de operaciones tan complejo como quieras, y para saber el resultado final, solo tenés que llamar a `calcular()` en el nodo raíz.

### Clases Principales

* **`Operacion` (Abstracta/Interfaz):** El componente base que define el método `calcular()`.
* **`Numero` (Hoja):** Representa un valor simple.
* **`Suma`, `Resta`, `Multiplicacion`, `Division` (Compuestos):** Representan las operaciones. Cada una tiene una `Operacion` a la izquierda y otra a la derecha.
