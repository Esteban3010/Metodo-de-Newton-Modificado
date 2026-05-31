# Método de Newton Modificado para Encontrar Raíces Reales

Este proyecto implementa en Python el método de Newton modificado para aproximar raíces reales de una función matemática dentro de un intervalo definido por el usuario.

El programa permite ingresar una función `f(x)`, calcula automáticamente sus derivadas primera y segunda, busca raíces en el intervalo indicado y finalmente muestra una gráfica de la función con las raíces encontradas.

## ¿Qué hace el programa?

El código aplica el método de Newton modificado usando la fórmula:

```latex
x_{n+1} = x_n - \frac{f(x_n)f'(x_n)}{(f'(x_n))^2 - f(x_n)f''(x_n)}