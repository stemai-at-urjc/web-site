---
author: ["Héctor Rodrigo Iglesias-Goldaracena", "Emanuele Schiavi"]
title: Primer seminario de Redes Neuronales Informadas por la Física (PINNs) en la asignatura de Ecuaciones en Derivadas Parciales
date: 2026-04-30
# description: Prueba 
ShowBreadCrumbs: false
---

# Introducción

Los días 19 de marzo y 23 de abril tuvieron lugar los primeros Seminarios de Redes Neuronales Informadas por la Física (**PINNs**) para la **resolución de ecuaciones diferenciales**. Se trata de un tipo de redes neuronales, alternativas a los tradicionales métodos numéricos, que permite resolver ecuaciones diferenciales. Se desarrollaron en el contexto de la asignatura Ecuaciones en Derivadas Parciales del Grado en Matemáticas y dobles grados con Matemáticas (Ingeniería Informática, Ingeniería del Software, Economía, y Magisterio), utilizando el lenguaje de programación MATLAB.

Tuvieron lugar en el Aula 001 del Aulario I del Campus de Móstoles de la Universidad, y fueron abiertos a toda la comunidad universitaria.

Desde el punto de vista técnico, las sesiones representaron un reto por varias razones. Por un lado, la instalación de MATLAB de los alumnos debía actualizarse con diferentes *toolboxes* de MATLAB que no se utilizan en otras asignaturas del Grado:
- [Deep Learning Toolbox](https://www.mathworks.com/products/deep-learning.html)
- [Statistics and Machine Learning Toolbox](https://www.mathworks.com/products/statistics.html)
- [Partial Differential Equation Toolbox](https://www.mathworks.com/products/pde.html)
- [Symbolic Math Toolbox](https://www.mathworks.com/products/symbolic.html)

<!-- Dado el conjunto de datos y etiquetas 
$\mathcal{D}={\mathbf{X}\times\mathbf{Y}=\\{(\mathbf{x}_j,\mathbf{y}_j)\\}}\_{j=1} ^N \subset \mathbb{R}^n\times \mathbb{R}^m $, hallar una función $\mathcal{P}$ tal que 
$$\mathcal{P}(\mathbf{x}_j)=\mathbf{y}_j \text{ para cada } j=1,...,N.$$ -->
    
---

# Desarrollo

Una vez los equipos de los alumnos estaban listos, la primera sesión del seminario consistió en un acercamiento desde un punto de vista matemático al Deep Learning, a través de la presentación del problema de **regresión de datos dispersos**. Definimos el **perceptrón multicapa** como la herramienta de referencia para resolver el problema de regresión. 

La búsqueda de un conjunto de parámetros del modelo que permita resolver este se realiza de forma iterativa, lo que implica recordar el algoritmo de descenso de gradiente e introducir su variante utilizada ubicuamente en entrenamiento de redes neuronales, el algoritmo de Adam. 

Por tratarse de un algoritmo de primer orden, se necesita calcular las derivadas de la función de coste asociada al problema de regresión de datos dispersos con un alto nivel de precisión. Por ello, se estudia el **algoritmo de diferenciación automática**, que permite calcular las derivadas de un campo escalar con toda la precisión que soporte la máquina.

Esta primera sesión concluye **aproximando la función** $x \mapsto \sin (x)$ en el dominio $[-\pi,\pi]$ con un perceptrón pequeño, de $2$ capas y $20$ neuronas en la primera capa. Para ello, se introducen los comandos propios de MATLAB para la generación de redes neuronales de tipo perceptrón multicapa (`featureInputLayer`, `fullyConnectedLayer`, `dlnetwork`).

{{< figure src="last_frame_of_sin_approximation.png" caption="Resultado de aproximar la función seno con un perceptrón de 2 capas." >}}


La segunda sesión inicia con la definición de PINNs. Se trata de un tipo de redes neuronales donde la función de coste, en lugar de ser el habitual error cuadrático promedio del problema de regresión de datos dispersos, es ahora la combinación lineal de funciones de pérdida debidas a la **ecuación diferencial**, a la **condición de contorno**, a la **condición inicial** y (opcionalmente) a **datos medidos** empíricamente sobre el fenómeno de estudio.

Se incluyen a continuación los problemas propuestos, en orden creciente de dificultad técnica:

1. Resolver el Problema de Valor Inicial y de Contorno de tipo parabólico asociado a la ecuación del calor de Fourier unidimensional en el dominio $I=(0,\pi)$ 

$$ 
    \begin{cases}
    u_t = u_{x x}, & \forall x \in (0, \pi) \times (0, + \infty)\\\
    u (0, t) = 0, & \forall t \in (0, + \infty)\\\
     u (\pi, t) = 0, & \forall t \in (0, + \infty)\\\
     u (x, 0) = \sin (5 x), & \forall x \in (0, \pi)
    \end{cases} $$

<!-- {{< figure src="DD_Fig.svg" caption="Comparación entre la solución analítica y la solución calculada mediante PINNs. Observamos que la condición de contorno en la frontera este no se han respetado, por lo que el modelo y el proceso de entrenamiento se deberían refinar más." >}} -->

2. Resolver el Problema de Valor Inicial y de Contorno de tipo parabólico asociado a la ecuación del calor de Fourier con término de absorción unidimensional en el dominio $I=(0,\pi)$

$$
\begin{cases}
u_t = u_{x x} - u + f(x,t), & \forall x \in (0, \pi) \times (0, + \infty)\\\
u_x (0, t) = 1, & \forall t \in (0, + \infty)\\\
u_x (\pi, t) = 0, & \forall t \in (0, + \infty)\\\
u (x, 0) = x-\frac{x^2}{2\pi}+1-\cos(3x), & \forall x \in (0, \pi)
\end{cases}
$$
con $f(x,t)=x-\frac{x^2}{2\pi}+\cos(2x)$.

3. Resolver el Problema de Valor Inicial y de Contorno de tipo hiperbólico asociado a la ecuación de onda
$$
\begin{cases}
u_{t t} (x, t) & = & \alpha^2 u_{x x} (x, t), & \forall x \in (0, 1) \times (0, 1)\\\
u (0, t) & = & 0, & \forall t \in [0, 1]\\\
u (L, t) & = & 0, & \forall t \in [0, 1]\\\
u (x, 0) & = & \sin (3 \pi x / L), & \forall x \in [0, 1]\\\
u_t (x, 0) & = & 0, & \forall x \in [0, 1]
\end{cases}
$$


{{< figure src="wave_equation_last_frame.jpg" caption="Comparación entre la solución analítica y la solución calculada mediante PINNs para el problema hiperbólico." >}}

4. Resolver el Problema de Valores Iniciales y de Contorno de tipo hiperbólico asociado a la ecuación de onda de Klein-Gordon con rozamiento definida en el dominio acotado $I = (0, L) \subset \mathbb{R}$,
$$
\begin{cases}
u_{t t} + 2 u_t + u = u_{x x} + f (x, t) & \forall (x, t) \in (0, L) \times (0, + \infty)\\\
u_x (0, t) = \sin (t) & \forall t \in (0, + \infty)\\\
u_x (L, t) = \sin (t) & \forall t \in (0, + \infty)\\\
u (x, 0) = 1 & \forall x \in (0, L)\\\
u_t (x, 0) = 1 + x + \cos (2 x) & \forall x \in (0, L)
\end{cases}
$$
siendo $L = \pi$ y el término de perturbación transitoria $f (x, t) =
(1 + 2 x) \cos (t)$.
5. Sea $\Omega \subset \mathbb{R}^2$ un dominio cuadrado definido por $\Omega = (0, \pi) \times (0, \pi)$. Resolver el problema elíptico asociado a la ecuación de Laplace y condiciones de contorno definidas por
$$
\begin{cases}
\Delta u = 0 & \forall (x, y) \in \Omega\\\
u (0, y) = 0 & \forall y \in (0, \pi)\\\
u (\pi, y) = 0 & \forall y \in (0, \pi)\\\
u (x, 0) = \sin (2 x) & \forall x \in (0, \pi)\\\
u (x, \pi) = 0 & \forall x \in (0, \pi)
\end{cases}
$$
con solución analítica 
$$u (x, y) = \left( \frac{1}{\sinh (2 \pi)} \right) \sinh (2 (\pi - y)) \sin
   (2 x) .$$

{{< figure src="Laplace_eastwesthomogeneity_evaluate.svg" caption="Comparación entre la solución analítica y la solución calculada mediante PINNs." >}}

6. Sea $\Omega \subset \mathbb{R}^2 $ 
un dominio acotado  del plano (un cuadrado en este caso) definido por 
$$
\Omega =(0,L)\times (0,L),\qquad L=1/2
$$
Resolver el Problema Elíptico asociado a la Ecuación de Poisson y condiciones de contorno de tipo mixto definidas por
$$
P(u)=\begin{cases}
-\Delta u = (2+\cos (2\pi y))\cos (\pi x) & \forall (x,y) \in \Omega \\\
u_x (0,y) = 0 & \forall y\in (0,L) \\\
u (L ,y ) = 1+\cos (4\pi y ) & \forall y \in (0,L)  \\\
u_y (x,0) = 0 & \forall  x \in (0,L) \\\
u_y (x,L) = 0 & \forall  x \in (0, L)
\end{cases}
$$

---

# Evaluación

El día 14 de mayo tuvo lugar una doble evaluación. Por un lado, fue la fecha del examen final escrito de la asignatura y, por otro, fue la fecha límite para subir un trabajo original práctico, este último constituyendo un $20 \\%$ de la nota de la asignatura. Al igual que en años anteriores, los estudiantes tuvieron que proponer y resolver un problema original utilizando los métodos analíticos clásicos vistos durante la asignatura, así como verificar la corrección de la solución mediante *software* de cálculo simbólico.

En el presente curso 2025/2026, el marco de trabajo PINNs constituyó una **carga de trabajo voluntaria y adicional** a la que constituyó la práctica en sus iteraciones anteriores. La práctica se evalúa siguiendo un conjunto de criterios comunes, tales como
- La presentación y la organización.
- La estructura y la formulación del problema matemático.
- El rigor y la corrección del análisis.
- La calidad de las conclusiones.
- La originalidad y la creatividad.

Los estudiantes que incluyen una sección PINNs en sus trabajos fueron además evaluados en términos de la corrección y adecuación de la implementación matemática y computacional. Resultados estadísticos tentativos derivados de estos seminarios supondrán contribuciones futuras a congresos de innovación educativa.