---
author: ["Alejandra Abalo-García", "Iván Ramírez"]
title: Práctica de Innovación Docente "Del Teorema de Bayes a la Inteligencia Artificial"
date: 2026-12-23
# description: Prueba 
ShowBreadCrumbs: false
draft: true
---

Los días 18 y 22 de diciembre tuvieron lugar, en la asignatura de Matemáticas III de la titulación en Ciencias Experimentales, dos sesiones lectivas cuyo objetivo fue vincular el conocimiento adquirido sobre el **Teorema de Bayes** y la **probabilidad condicionada** con algunos de los desarrollos actuales de la Inteligencia Artificial, en particular con las **redes neuronales artificiales**.

La propuesta fue diseñada para comenzar desde cero, por lo que no se presuponen conocimientos previos sobre Inteligencia Artificial, redes neuronales o programación en Python.

La práctica se fundamenta en las siguientes ideas:
- El Teorema de Bayes permite actualizar la probabilidad de una hipótesis cuando se dispone de nueva evidencia.
- Las redes neuronales son modelos computacionales que aprenden patrones a partir de ejemplos. Están formadas por unidades conectadas entre sí y ajustan sus parámetros durante un proceso denominado entrenamiento. Una vez entrenadas, pueden utilizarse para realizar predicciones.
- Es importante señalar que Bayes y las redes neuronales son enfoques diferentes. Sin embargo, compararlos ofrece una oportunidad para conectar los conceptos estadísticos de la asignatura con herramientas actuales de Inteligencia Artificial.



---

# Desarrollo y organización

La práctica se realizó utilizando el lenguaje de programación Python, a través de [Google Colab (Google Colaboratory)](https://colab.research.google.com/). 

- Python es uno de los lenguajes más utilizados en análisis de datos, estadística e Inteligencia Artificial.
- Google Colab es un entorno de programación en la nube que permite escribir y ejecutar código Python desde un navegador web sin necesidad de instalar Python.

El material de la actividad se proporcionará en forma de cuaderno o notebook. Este documento combina celdas de código, en las que se ejecutan instrucciones Python, y celdas de texto, que contienen explicaciones e indicaciones para seguir la práctica.

## Primera sesión

Tuvo un carácter introductorio y guiado. Se explicó qué es la Inteligencia Artificial y cómo se organiza una red neuronal artificial. A continuación, se trabajó con un *script* preparado en Python. El objetivo fue seguir los diferentes comandos, comprender los datos que recibe el modelo (*inputs*), cómo se entrena y cómo genera predicciones (*outputs*). 

Se incluye a continuación el preámbulo y el primer ejercicio la práctica guiada "¿Cómo se entrena una red neuronal?". <!--  Es importante resaltar que el lenguaje matemático utilizado en la práctica es más informal al no tratarse de una titulacion de Ingeniería o Matemáticas. -->

---

### Práctica: ¿cómo se entrena una red neuronal?

**Idea clave:** entrenar un modelo es buscar los parámetros **más probables** dados los datos, usando el teorema de Bayes.

Completa las celdas marcadas con `# TODO`. Si una comprobación muestra ✅, vas bien.


#### 1. De Bayes a una función de coste

Llamamos $\theta$ a los parámetros del modelo. Por Bayes:
$$P(\theta\mid\text{datos}) \;\propto\; P(\text{datos}\mid\theta)\cdot P(\theta)$$

- $P(\text{datos}\mid\theta)$: si el ruido es normal, es **grande cuando los errores del modelo son pequeños**.
- $P(\theta)$: si suponemos $\theta\sim N(0,\tau^2)$, es **grande cuando los parámetros son pequeños**.

Tomando $-\log$, buscar el $\theta$ más probable equivale a buscar el que hace **mínimo** el coste:
$$
\text{coste}(\theta) = \underbrace{\sum_i \big(y_i - \text{modelo}(x_i)\big)^2}_{\text{error}} + \lambda \underbrace{\sum_j \theta_j^2}\_{\text{tamaño de los parámetros}}
$$
$\lambda$ indica cuánto pesa lo que creíamos antes de ver los datos ($\lambda=0$: nada).

**Ejercicio 1**

Programa la función de coste. *Pista:* `(t**2).sum()` suma los cuadrados de los elementos de un tensor `t`.

```python
def coste(prediccion, y, parametros, lam):
    # TODO: función de error
    error = None   
    # TODO: suma de los cuadrados de todos los parámetros
    tamano = None  
    return error + lam * tamano


comprobar(
    coste(torch.tensor([1.0, 2.0]), 
        torch.tensor([0.0, 4.0]), 
        [torch.tensor(3.0)], lam=0.5) == 5 + 0.5 * 9,
    "Función de coste correcta"
)
```

---



Al final de esta sesión, se espera que el alumnado haya sido capaz de:
- Reconocer los conceptos básicos de las redes neuronales.
- Identificar las partes principales de una red neuronal y comprender el proceso general de entrenamiento.
- Familiarizarse con el *script* en Python y con su ejecución en la plataforma Google Colab.
- Interpretar las predicciones y la métrica de exactitud obtenida en el ejemplo guiado.


## Segunda sesión

La segunda sesión aplicó el *script* de Python trabajado en la sesión anterior al [conjunto de datos](https://archive.ics.uci.edu/dataset/159/magic+gamma+telescope) generado por el *MAGIC Gamma Telescope* (Bock, 2004), depositado en el UCI Machine Learning Repository bajo la licencia CC BY 4.0. 

Esta segunda sesión contenía el reto de experimentar
con el modelo y tratar de conseguir la mayor exactitud (*accuracy*) posible sobre estos datos de
evaluación. En este sentido, los alumnos compitieron para identificar la configuración que consigue el mejor resultado. Se incluye a continuación el preámbulo y los términos de la competición de la segunda práctica:

---

**🏆 Reto: ¿quién detecta mejor los rayos gamma?**

El telescopio **MAGIC** (La Palma) observa los destellos de luz que producen en la atmósfera las partículas que llegan del espacio.
Algunos destellos los producen **rayos gamma** (la señal que interesa a los astrofísicos), pero la mayoría son **ruido de fondo** causado por otras partículas (hadrones).

De cada destello tenemos 10 medidas de la forma de su imagen en la cámara (longitud, anchura, brillo, ángulo…). Los datos son **simulaciones** por ordenador de lo que ve el telescopio, que es como los físicos preparan estos clasificadores antes de usarlos con datos reales.
**Tu misión:** diseñar una red que decida si cada destello es gamma o fondo.

**Reglas**
- Tu red puede tener como máximo **10 neuronas en total** (sumando todas las capas).
- Solo puedes cambiar la celda **"Tu red"**.
- Gana quien consiga el mayor **acierto en test**.

**Los datos están divididos en tres partes:**
- **Entrenamiento** (500 eventos): con ellos aprende la red.
- **Validación** (2000 eventos): para comparar tus redes y elegir la mejor. La red no los usa para aprender.
- **Test** (5706 eventos): se mira **una sola vez**, al final, con tu red elegida. Ese es tu resultado en el reto.

{{< figure src="reto_red_neuronal_1_1.png" caption="Exploración de las dimensiones fAlpha y fLength del conjunto de datos." >}}

El entrenamiento es **igual que en la práctica anterior**: coste = error + λ · tamaño de los parámetros.
La única diferencia es que ahora la red da la probabilidad de cada clase (gamma o fondo), y el error mide lo poco probable que le parece la clase correcta.

---

Se proporcionó también una serie de códigos para facilitar el entrenamiento, permitir la rápida modificación de los hiperparámetros de la red e ilustrar tanto la evolución de las métricas de calidad sobre los conjuntos de entrenamiento y validación como el porcentaje de acierto en el conjunto de datos de test.

Al final de esta sesión, se espera que el alumnado haya sido capaz de:
- Aplicar los conceptos de la primera sesión a un nuevo conjunto de datos.
- Explicar cómo influyen los parámetros y las decisiones de configuración en el rendimiento de una red neuronal.
- Comparar resultados utilizando una métrica común: *accuracy*.


<!-- Al terminar la segunda sesión, se encuestó anónimamente a los alumnos por su grado de satisfacción con al actividad y su interés en las redes neuronales. -->