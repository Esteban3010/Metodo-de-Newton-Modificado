# Método de Newton Modificado para Encontrar Raíces Reales

Este proyecto implementa en Python el método de Newton modificado para aproximar raíces reales de una función matemática dentro de un intervalo definido por el usuario.

El programa permite ingresar una función `f(x)`, calcula automáticamente sus derivadas primera y segunda, busca raíces en el intervalo indicado y finalmente muestra una gráfica de la función con las raíces encontradas.

## Descripción breve

Implementación en Python del método de Newton modificado para encontrar raíces reales de funciones en un intervalo dado. El programa calcula automáticamente la primera y segunda derivada con SymPy, aplica el método desde múltiples puntos iniciales, filtra raíces repetidas y muestra una gráfica de la función junto con las raíces encontradas.

## ¿Qué hace el programa?

El código aplica el método de Newton modificado usando la siguiente fórmula:

```latex
x_{n+1} = x_n - \frac{f(x_n)f'(x_n)}{(f'(x_n))^2 - f(x_n)f''(x_n)}
```

A diferencia del método de Newton tradicional, esta versión utiliza también la segunda derivada, lo que puede mejorar el comportamiento del método cuando existen raíces con multiplicidad mayor que uno.

El programa realiza los siguientes pasos:

1. Solicita al usuario una función matemática `f(x)`.
2. Calcula simbólicamente:

   * La función original.
   * La primera derivada.
   * La segunda derivada.
3. Convierte esas expresiones simbólicas en funciones numéricas.
4. Solicita un intervalo `[a, b]`.
5. Divide el intervalo en varios puntos iniciales.
6. Aplica el método de Newton modificado desde cada punto inicial.
7. Elimina raíces repetidas usando una tolerancia.
8. Muestra las raíces encontradas.
9. Grafica la función y marca las raíces sobre el eje `x`.

## Tecnologías utilizadas

* Python
* NumPy
* SymPy
* Matplotlib
* Google Colab o Jupyter Notebook

## Requisitos

Antes de ejecutar el proyecto, asegúrate de tener instaladas las siguientes librerías:

```bash
pip install numpy sympy matplotlib
```

Si el proyecto se ejecuta en Google Colab, normalmente estas librerías ya vienen instaladas.

## Cómo ejecutar el proyecto

### Opción 1: Ejecutar en Google Colab

1. Abre Google Colab.
2. Sube el archivo `.ipynb`.
3. Ejecuta la celda principal del notebook.
4. Ingresa los datos solicitados por consola.

### Opción 2: Ejecutar en Jupyter Notebook local

1. Instala Jupyter Notebook si no lo tienes instalado:

```bash
pip install notebook
```

2. Abre Jupyter Notebook:

```bash
jupyter notebook
```

3. Abre el archivo `.ipynb`.
4. Ejecuta la celda principal del programa.
5. Ingresa los datos solicitados por consola.

### Opción 3: Ejecutar como archivo Python

También puedes copiar el código a un archivo llamado, por ejemplo:

```bash
newton_modificado.py
```

Luego ejecútalo con:

```bash
python newton_modificado.py
```

## Cómo ingresar los datos

El programa solicita los datos de forma interactiva usando `input()`.

Primero pide la función:

```txt
Ingrese la función f(x):
```

Ejemplo:

```txt
x^3 - x
```

También puedes escribirla usando la sintaxis de Python:

```txt
x**3 - x
```

El programa reemplaza automáticamente el símbolo `^` por `**`.

Luego solicita el intervalo donde se buscarán las raíces:

```txt
Ingrese el límite inferior a:
Ingrese el límite superior b:
```

Ejemplo:

```txt
Ingrese el límite inferior a: -2
Ingrese el límite superior b: 2
```

Con esos datos, el programa buscará raíces reales de la función dentro del intervalo `[-2, 2]`.

## Ejemplo de ejecución

Entrada:

```txt
Ingrese la función f(x): x^3 - x
Ingrese el límite inferior a: -2
Ingrese el límite superior b: 2
```

Salida esperada aproximada:

```txt
Raíces encontradas:
x = -1.0000000000
x = 0.0000000000
x = 1.0000000000
```

Además, se mostrará una gráfica de la función con las raíces marcadas sobre el eje `x`.

## Formato correcto para las funciones

La función debe escribirse usando la variable `x`.

Ejemplos válidos:

```txt
x^2 - 4
x^3 - x
sin(x)
cos(x)
exp(x) - 2
log(x) - 1
sqrt(x) - 3
x^4 - 5*x^2 + 4
```

Recomendaciones importantes:

* Usa siempre `x` como variable.
* Para multiplicar, escribe el operador `*`.
* Escribe `2*x`, no `2x`.
* Puedes usar funciones compatibles con SymPy como `sin`, `cos`, `exp`, `log`, `sqrt`, entre otras.
* Si usas `log(x)`, evita intervalos donde `x <= 0`.
* Si usas `sqrt(x)`, evita intervalos donde la función no esté definida en los números reales.
* El intervalo debe ser real y finito.

## Parámetros internos del método

El código usa algunos valores definidos por defecto:

```python
EPSILON_DEFAULT = 1e-6
MAX_ITER_DEFAULT = 100
TOL_RAIZ = 1e-5
```

Significado:

* `EPSILON_DEFAULT`: tolerancia usada para determinar la convergencia del método.
* `MAX_ITER_DEFAULT`: número máximo de iteraciones por cada punto inicial.
* `TOL_RAIZ`: tolerancia usada para evitar guardar raíces repetidas.

Además, el intervalo se divide en varios puntos iniciales para intentar encontrar múltiples raíces dentro del rango indicado.

## Cómo se pasan los datos al programa

Actualmente, el programa no recibe datos desde archivos externos como CSV, Excel o JSON.

Los datos se pasan directamente por consola cuando el programa los solicita:

1. Se ingresa la función matemática.
2. Se ingresa el límite inferior del intervalo.
3. Se ingresa el límite superior del intervalo.

Ejemplo:

```txt
Ingrese la función f(x): x^2 - 4
Ingrese el límite inferior a: -5
Ingrese el límite superior b: 5
```

En este caso, el programa buscará raíces reales de la función `x^2 - 4` dentro del intervalo `[-5, 5]`.

## Salida del programa

El programa entrega dos resultados principales:

1. Una lista de raíces aproximadas encontradas dentro del intervalo.
2. Una gráfica de la función, donde se marcan las raíces sobre el eje `x`.

Ejemplo de salida:

```txt
Raíces encontradas:
x = -2.0000000000
x = 2.0000000000
```

## Limitaciones

El método numérico puede no encontrar todas las raíces en algunos casos, especialmente si:

* La función tiene discontinuidades.
* El intervalo es demasiado grande.
* Hay raíces muy cercanas entre sí.
* El denominador de la fórmula se acerca demasiado a cero.
* La función no está definida en parte del intervalo.
* La raíz depende de un punto inicial muy específico.
* La función presenta comportamientos muy irregulares.

Por esta razón, los resultados deben interpretarse como aproximaciones numéricas.

## Estructura sugerida del repositorio

```txt
newton-modificado/
│
├── colab.ipynb
├── README.md
└── requirements.txt
```

El archivo `requirements.txt` puede contener:

```txt
numpy
sympy
matplotlib
```

## Autor

Proyecto académico desarrollado en Python para el análisis numérico de raíces reales usando el método de Newton modificado.
