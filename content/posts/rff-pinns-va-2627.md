---
author: ["Héctor Rodrigo Iglesias-Goldaracena", "Emanuele Schiavi"]
title: Redes Neuronales Informadas por la Física (PINNs) para el procesamiento de imágenes en Visión Artificial
date: 2026-11-25
# description: Prueba 
ShowBreadCrumbs: false
---

Los días 12, 17 y 24 de noviembre tuvieron lugar los primeros Seminarios de Redes Neuronales Informadas por la Física (**PINNs**) para la **resolución de tareas de procesamiento de imágenes**, tales como la eliminación de ruido (*denoising*), la recuperación de información perdida (*inpainting*), y el desemborronamiento y la recuperación de frecuencias perdidas en la imagen (*deconvolution*). Tuvieron lugar en el contexto de la asignatura Visión Artificial del cuarto curso del Grado en Ingeniería Electrónica, Industrial y Automática, utilizando el lenguaje de programación MATLAB.

Tuvieron lugar en el aula habitual de clase, el Seminario 003 del edificio de Laboratorios Polivalentes I del Campus de Móstoles de la Universidad, y fueron abiertos a toda la comunidad universitaria. En este sentido, **cuatro estudiantes del Máster Universitario en Visión Artificial** asistieron también a estas clases, prueba del interés que suscita los modelos de Aprendizaje Profundo y la Visión Artificial entre las nuevas generaciones de estudiantes.

---

# Desarrollo

## Primera sesión

Esta sesión siguió una línea similar a la [experiencia piloto en el grado en Matemáticas](pinns-mates-2526.md) que tuvo lugar el curso pasado sobre la aplicación de PINNs a las ecuaciones diferenciales, su ámbito de aplicación "natural". En este sentido, iniciamos acercándonos al Deep Learning a través de la presentación del problema de **regresión de datos dispersos**. Definimos el **perceptrón multicapa** como la herramienta de referencia para resolver el problema de regresión. Para resolver este problema, recordamos brevemente algoritmos iterativos de primer orden tales como el descenso de gradiente e introducimos su variante más utilizada para entrenar redes neuronales, Adam.

Seguidamente, dado que el algoritmo requiere el cálculo de las derivadas de la función de coste del problema de regresión respecto de todos los parámetros de la red, estudiamos el **algoritmo de diferenciación automática**, que nos permite calcular estas derivadas con toda la precisión que soporta la máquina. De igual manera a la experiencia piloto, la primera sesión cerró aproximando la función $x \mapsto \sin (x)$ en el dominio $[-\pi,\pi]$ con un perceptrón pequeño, de $2$ capas y $20$ neuronas en la primera capa.

## Segunda sesión

La segunda sesión diverge de los conceptos presentados a los estudiantes de Matemáticas: en lugar de plantear y resolver diversas ecuaciones diferenciales, la novedad de este ciclo de seminarios fue llevar las PINNs, habitualmente utilizadas para resolver ecuaciones diferenciales, al ámbito del procesamiento de imagen. 

Hacemos esta unión apoyándonos en el modelo de ruido gaussiano de imagen digital, uno de los más utilizados y estudiados en la literatura, según el cual una imagen ideal (e.d., sin ruido) $u$ se ve contaminada por medio de ruido gaussiano a través de

$$f=u+n, \qquad n\sim\mathcal{N}(0,\sigma), \quad \sigma>0.$$

Consierando un dominio abierto $\Omega$, que podemos asumir como un rectángulo abierto de ancho $W$ y alto $H$. Recordamos de sesiones anteriores el **modelo lineal de eliminación de ruido gaussiano**, 
$$
    \tag{ML}
        E(u)=\int_{\Omega}|\nabla u|^2\text{d}\boldsymbol{x}  +  \lambda \int_{\Omega} (u-f)^2\text{d}\boldsymbol{x}, 
$$
para el cual  $$\nabla E(u) = -\Delta u + \lambda(u-f).$$ Imponiendo las condiciones necesarias de primer orden, obtenemos la ecuación de Euler-Lagrange $(\nabla E(u)=0)$ del funcional, $$-\Delta u+\lambda (u-f)=0.$$
Complementamos la ecuación de Euler-Lagrange del funcional con la condición de flujo nulo a través de la frontera

$$ \tag{EDP}
\begin{cases}
\- \Delta u + \lambda (u-f)= 0, & (x,y) \in \Omega \\\
\nabla u \cdot \boldsymbol{n}= 0, & (x,y) \in \partial \Omega
\end{cases}
$$

 <!-- \lambda (u - f) = 0, & (x,y) \in \Omega \\\ -->

formulando así una ecuación diferencial para la imagen $u$ complementada con las condiciones de contorno Neumann homogéneas en el borde de la imagen, $\partial \Omega$, que determinan las condiciones de flujo nulo a través de la frontera. 


Se define entonces un MLP, $u_\theta:\mathbb{R}^2\mapsto\mathbb{R}$, que deberá minimizar la combinación lineal de dos funciones de coste, es decir,

$$\mathcal{L}(\theta) = \mathcal{L}_\text{Phys}(\theta)+\mu \mathcal{L}\_\text{BC}(\theta), \qquad \mu>0.$$

En términos imprecisos: el primero de los sumandos, $\mathcal{L}_\text{Phys}(\theta)$ mide la discrepancia de la solución generada por la red respecto de la expresión $-\Delta u\_{\theta} + \lambda (u\_\theta-f) = 0$. El segundo de los sumandos mide el cumplimiento del modelo de las condiciones Neumann en la frontera del dominio. 

Tras definir y entrenar este modelo en MATLAB, concluye la sesión considerando la **formulación variacional del modelo lineal de eliminación de ruido en imagen**. Esta idea se fundamenta en resolver el modelo $\text{(ML)}$ en lugar del modelo $\text{(EDP)}$, lo cual trae varias ventajas:

- Desde el punto de vista de la **programación**, este enfoque resulta menos complejo de programar porque elimina la distinción entre "puntos en la frontera" y "puntos en el interior".
- Desde el punto de vista **computacional**, el cálculo del operador laplaciano $\Delta u=u_{x x}+u_{y y}$ requiere aplicar dos veces el algoritmo de diferenciación automática. En cambio, el cálculo de $\nabla u$ requiere aplicar dos veces menos el algoritmo de diferenciación automática, ahorrando memoria de cómputo y reduciendo el tiempo de ejecución.
- Desde el punto de vista **matemático**, la formulación variacional "relaja" los requisitos que debe cumplir la solución, ya que no hace falta que las derivadas segundas estén acotadas, o ni siquiera que existan, ya que no aparecen en la formulación integral.

## Tercera sesión

La última sesión inicia viendo las analogías y las diferencias entre la implementación en MATLAB de los modelos $\text{(EDP)}$ y $\text{(ML)}$. Si bien los modelos propuestos han sido evaluados con imágenes sintéticas sencillas, observamos empíricamente que carecen de la capacidad de representación de imágenes naturales, que tienen una mayor complejidad estructural. Esto es lo que se conoce como el **sesgo espectral** de la red.

Para remediarlo, se introducen las [**Random Fourier Features**, presentadas en 2020 por Tancik y colaboradores](https://proceedings.neurips.cc/paper_files/paper/2020/hash/55053683268957697aa39fba6f231c68-Abstract.html). La idea es introducir una función de preprocesado al modelo, para que su *input* pase de ser bidimensional a tener una dimensionalidad mayor. En efecto, consideran dos hiperparámetros nuevos, $M\in\mathbb{N}$ y $\tau>0$ y definen la matriz
$$
B = \left( \begin{array}{cc} \color{orange}{b_{1,x}} & \color{orange}{b_{1,y}} \\\ \color{olive}{b_{2,x}} & \color{olive}{b_{2,y}} \\\ \vdots & \vdots \\\ \color{blue}{b_{M,x}} & \color{blue}{b_{M,y}} \end{array} \right) = \left( \begin{array}{c} \color{orange}{\boldsymbol{b}_1^{\top}} \\\ \color{olive}{\boldsymbol{b}_2^{\top}} \\\ \vdots \\\ \color{blue}{\boldsymbol{b}_M^{\top}} \end{array} \right) \in \mathbb{R}^{M \times 2},
$$
donde cada $\boldsymbol{b}_i\in\mathbb{R}^2$ es un vector de dos variables aleatorias independientes e idénticamente distribuidas (i.i.d.) según una distribución normal $\mathcal{N}(0,\tau)$. Dado ahora un *input* $\boldsymbol{v}\in\mathbb{R}^2$,

$$ B\boldsymbol{v}= \left( \begin{array}{c} \langle {\color{orange}{\boldsymbol{b}_1^{\top}}}, \boldsymbol{v} \rangle \\\ \langle {\color{olive}{\boldsymbol{b}_2^{\top}}}, \boldsymbol{v} \rangle \\\ \vdots \\\ \langle {\color{blue}{\boldsymbol{b}_M^{\top}}}, \boldsymbol{v} \rangle \end{array} \right) \in \mathbb{R}^{M \times 1}. $$

Definimos entonces la **función de preprocesado RFF** de $\boldsymbol{v}$ como la concatenación de los vectores  $\cos (2 \pi B\boldsymbol{v}) \in \mathbb{R}^{M \times 1}$ y
$\sin (2 \pi B\boldsymbol{v}) \in \mathbb{R}^{M \times 1}$ a lo largo de la primera dimensión, es decir, 

$$\gamma(\boldsymbol{v}) = \left( \begin{array}{c} \cos(2\pi B\boldsymbol{v}) \\\ \sin(2\pi B\boldsymbol{v}) \end{array} \right) \in \mathbb{R}^{2M \times 1}.$$

Posteriormente, modificamos el código de entrenamiento del modelo para tener en consideración la función de preprocesado recién definida. 

Una vez han sido fijados los parámetros del modelo (MLP) y de la función de preprocesado (RFF), el marco RFF-PINNs permite resolver otras tareas del procesamiento de imagen únicamente variando el **cálculo de la función de coste**. Cerramos la sesión recordando y viendo en código las energías (lineales) a minimizar para el problema de deconvolución

$$E(u)=\int_\Omega |\nabla u|^2 \text{d}\boldsymbol{x} + \lambda \int_\Omega (h \circledast u - f)^2 \text{d} \boldsymbol{x},$$

donde $h$ es el kernel de emborronamiento del problema, y de *inpainting*,

$$E(u)=\int_\Omega |\nabla u|^2 \text{d}\boldsymbol{x}+\int_\Omega \lambda(\boldsymbol{x}) (u-f)^2 \text{d} \boldsymbol{x},$$
donde $\lambda(\boldsymbol{x})$ es una máscara que determina qué datos son fiables y cuáles no.

{{< figure src="turtle_gray_masked.png" caption="Imagen con texto." >}}

{{< figure src="pred_5000.png" caption="Imagne restaurada por proceso de inpainting."  >}}

---

Al término de la última sesión, se presentó el enunciado de la práctica entregable basada en los contenidos de estas tres sesiones, así como de las sesiones previas sobre cálculo variacional para el procesamiento de imágenes, proponiendo algunos puntos de interés o posibles problemas para elaborar y resolver. 

Se espera que los resultados derivados de esta experiencia formativa constituyan contribuciones futuras a congresos de innovación educativa.